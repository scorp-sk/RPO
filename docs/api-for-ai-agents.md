# RPO API – guide for AI agents

This guide tells an AI agent (or the developer wiring one up) how to call the RPO API correctly.
The API answers three questions about Slovak legal entities and entrepreneurs:

1. **Who is this IČO?** Current name, registered address, dates, source register, IČ DPH.
2. **Is this IČ DPH valid?** Is it in the list of registered VAT payers of the Financial
   Administration of the SR, is its holder a VAT payer, and under which paragraph is it registered?
3. **What is the IČ DPH of this IČO?**

It does **not** do name search, history, statutory bodies, owners or financial statements.
If the user only knows a company name, ask them for the IČO instead of guessing one.

## Connection

| | |
| --- | --- |
| Base URL | `https://rpo.webygroup.sk/rpo/v1` (a self-hosted installation has its own host; the path stays `/rpo/v1`) |
| Method | `GET` only (anything else returns `405`) |
| Auth | `Authorization: Bearer <token>` header; tokens look like `rpo_…` |
| Response | `application/json`, UTF-8, Slovak diacritics are not escaped |

Always send the token in the header. A `?token=` query parameter also works, but it ends up in
server logs. Never print the token in output shown to the user.

## Which endpoint to call

| The user gives you… | Call |
| --- | --- |
| an IČO and wants company details | `GET /search?identifier={IČO}` |
| several IČO | `GET /search?identifier={A}&identifier={B}…` (up to 100 per call) |
| an IČ DPH (`SK…`) to verify | `GET /vat?vatId={IČ DPH}` |
| an IČO and only needs the IČ DPH | `GET /vat?identifier={IČO}` (or read `vatId` from `/search`) |
| an RPO record `id` from an earlier response | `GET /entity/{id}` |

Prefer one batch call over many single calls. A batch counts as one request in the token
statistics.

## Normalize the input first

**IČO** – the API matches it exactly as an 8-character string.

- Remove spaces and other separators: `313 228 32` → `31322832`.
- Left-pad with zeros to 8 digits: `151742` → `00151742`. Without the zeros nothing is found.
- An IČO is digits only. If the value has letters or more than 8 digits, it is not an IČO; it may
  be an IČ DPH (`SK` + 10 digits) or a DIČ (10 digits). Ask the user or use `/vat`.

**IČ DPH** – the API normalizes it for you: spaces and letter case are ignored, and 10 digits
without a prefix get `SK` (`sk 2020 317 068` → `SK2020317068`). Only Slovak IČ DPH (`SK` +
10 digits) can be checked. For other EU countries the API answers `valid: false`; it is not a
VIES check, so tell the user so instead of reporting such a number as invalid.

URL-encode parameter values (`curl --data-urlencode`, `urllib.parse.urlencode`, …).

## `GET /search?identifier={IČO}`

```bash
curl -s -G -H "Authorization: Bearer $RPO_TOKEN" \
  "https://rpo.webygroup.sk/rpo/v1/search" --data-urlencode "identifier=31322832"
```

Single IČO → `results` is an **array**:

```json
{
  "results": [
    {
      "id": 1003617,
      "identifier": "31322832",
      "fullName": "SLOVNAFT, a.s.",
      "address": {
        "street": "Vlčie hrdlo",
        "regNumber": null,
        "buildingNumber": "1",
        "postalCode": "82412",
        "municipality": "Bratislava"
      },
      "establishment": "1992-05-01",
      "termination": null,
      "sourceRegister": {
        "code": "1",
        "registrationOffice": "Mestský súd Bratislava III",
        "registrationNumber": "Sa/426/B"
      },
      "vatId": "SK7120001713",
      "vatPayer": true,
      "vatRegistrationType": "§4b"
    }
  ],
  "lastUpdate": "2026-11-26",
  "license": "1. ŠÚ SR ako správca…"
}
```

Two or more distinct IČO → `results` is an **object keyed by IČO** in request order; an IČO
that was not found maps to `[]`:

```json
{
  "results": {
    "31322832": [{ "id": 1003617, "fullName": "SLOVNAFT, a.s.", "…": "…" }],
    "99999998": []
  },
  "lastUpdate": "2026-11-26",
  "license": "…"
}
```

Your code must handle both shapes: check whether `results` is a list or an object. Duplicate
IČO in one request count as one, so `identifier=A&identifier=A` returns the array shape.

### How to read the records

- **Empty `results`** (or `[]` for an IČO): no entity with that IČO in RPO. Check the padding
  before you tell the user it does not exist.
- **More than one record** for one IČO is normal (e.g. a terminated entity and a newer one that
  reuses the IČO). The active entity is the one with `termination: null`. If every record has a
  `termination` date, the entity no longer exists.
- **Terminated entity**: `fullName` and all `address` fields are `null`. Say "terminated on
  {termination}" rather than "no name".
- **Address**: build it as `{street} {regNumber}/{buildingNumber}, {postalCode} {municipality}`,
  leaving out the parts that are `null`. When `street` is `null` (small villages), use the
  municipality in its place: `{municipality} {regNumber}`. `postalCode` has no space; Slovak
  format is `824 12`.
- **`sourceRegister.code`** (codelist CL010112): `1` = business register (*obchodný register*),
  `2` = trade register (*živnostenský register*), others are e.g. lawyers' chamber, municipality,
  non-profit registers. `null` if RPO does not state one.
- **`vatId`**: IČ DPH registered for the IČO, otherwise `null`. `null` means "no IČ DPH",
  not "unknown". A non-null `vatId` does **not** by itself mean a VAT payer: check `vatPayer`.
- **`vatPayer`**: `true` = VAT payer (§4, §4b, §5 of the VAT Act). `false` = no IČ DPH, or only
  identified for VAT (§7, §7a): such a person has an IČ DPH (e.g. for services bought from
  abroad) but does not charge VAT on its invoices.
- **`vatRegistrationType`**: the paragraph of the VAT Act the IČ DPH is registered under
  (`§4`, `§4b`, `§5`, `§7`, `§7a`), `null` without IČ DPH.
- **`lastUpdate`**: the date of the RPO data. Mention it when the answer depends on freshness
  (e.g. "according to RPO as of 2026-11-26").

## `GET /vat?vatId={IČ DPH}` / `GET /vat?identifier={IČO}`

```bash
curl -s -G -H "Authorization: Bearer $RPO_TOKEN" "https://rpo.webygroup.sk/rpo/v1/vat" \
  --data-urlencode "vatId=SK1020000135" --data-urlencode "vatId=SK1020000212" \
  --data-urlencode "vatId=SK1234567890"
```

```json
{
  "results": [
    { "vatId": "SK1020000135", "valid": true, "vatPayer": true, "registrationType": "§4", "identifier": "36151475", "fullName": "JUDr. Beáta Krausová" },
    { "vatId": "SK1020000212", "valid": true, "vatPayer": false, "registrationType": "§7a", "identifier": "34896821", "fullName": "Pavol Popaďak" },
    { "vatId": "SK1234567890", "valid": false, "vatPayer": false, "registrationType": null, "identifier": null, "fullName": null }
  ],
  "lastUpdate": "2026-11-26",
  "source": "Finančná správa SR – Zoznam registrovaných platiteľov DPH"
}
```

- `results` is **always an array**, one item per distinct value, in request order (here the
  shape does not change with the number of values).
- Send either `vatId` or `identifier`, never both in one call (`400`).
- `valid: true` means the IČ DPH exists: it is in the list of the Financial Administration under
  any kind of registration.
- `vatPayer` tells whether the holder is a VAT payer: `true` for §4 (VAT payer), §4b (VAT group)
  and §5 (foreign person); `false` for persons only *identified* for VAT (§7, §7a). When the user
  asks "is X a VAT payer?" (*platiteľ DPH*), answer from `vatPayer`, not from `valid`.
- `registrationType` is the paragraph of the VAT Act (`§4`, `§4b`, `§5`, `§7`, `§7a`); quote it
  when the user asks under which paragraph the IČ DPH is registered.
- With `identifier=`, an IČO without IČ DPH gives `vatId: null, valid: false, vatPayer: false`.
- **VAT group**: all members share one IČ DPH. `vatId=` returns the group itself
  (`identifier: null`, `fullName: "Skupina DPH zastupovaná: …"`); `identifier=` returns the
  member with the group's IČ DPH.
- `lastUpdate` here is the date of the VAT payer list, which can differ from the RPO date.

## `GET /entity/{id}`

Returns one record (same fields as a `/search` result item) plus `lastUpdate` and `license`
at the top level. `id` is the RPO record ID from `/search`, not an IČO. Use it only to re-read
a record you already found.

## Errors

Every error is JSON with a `message`:

```json
{ "message": "No record found", "_links": { "self": { "href": "/rpo/v1/entity/1", "templated": false } } }
```

| HTTP | `message` | What to do |
| --- | --- | --- |
| 400 | `No parameters specified in search request` | add `identifier` (or `vatId`) |
| 400 | `Request not understood` | one of the values is empty; remove it |
| 400 | `Invalid input parameter` | more than 100 values, URL over 4096 chars, `vatId` + `identifier` together, or a non-numeric `id`; split or fix the request |
| 401 | `Unauthorized` | token missing, wrong or revoked; do not retry, ask the user for a valid token |
| 404 | `No record found` | `/entity/{id}` does not exist |
| 404 | `Page Not Found` | wrong path; check the `/rpo/v1` prefix |
| 405 | `Method Not Allowed` | use `GET` |
| 500 | `Internal Server Error` | retry once or twice with a short back-off, then report the failure |

"Not found" for `/search` and `/vat` is **not** an error: it is `200` with an empty result or
`valid: false`.

## Rules for answering the user

- Report only what the API returned. Do not fill in a missing address, IČ DPH or name from
  memory.
- Data comes from RPO (Statistical Office of the SR) under CC BY 4.0. If you publish or store the
  data, keep the attribution from the `license` field. In a chat answer, a short source note is
  enough, e.g. "Source: RPO, ŠÚ SR (CC BY 4.0), data as of {lastUpdate}".
- For `/vat` answers cite the `source` field (Financial Administration of the SR).
- This is not an official service of the Statistical Office or the Ministry of Interior of the SR.
  For legally binding confirmation, point the user to the official registers.

## Tool definitions

Ready-made definitions for function calling (JSON Schema). The agent's runtime maps them to the
HTTP calls above and adds the `Authorization` header itself, so the model never sees the token.

```json
[
  {
    "name": "rpo_search_by_ico",
    "description": "Look up Slovak legal entities and entrepreneurs in the Register of Legal Entities (RPO) by IČO. Returns current name, registered address, establishment and termination dates, source register and IČ DPH. One IČO can have several records; the active one has termination = null. Does not search by name.",
    "input_schema": {
      "type": "object",
      "properties": {
        "ico": {
          "type": "array",
          "items": { "type": "string", "pattern": "^[0-9]{8}$" },
          "minItems": 1,
          "maxItems": 100,
          "description": "IČO as 8 digits, left-padded with zeros and without spaces (e.g. \"00151742\")."
        }
      },
      "required": ["ico"]
    }
  },
  {
    "name": "rpo_check_vat_id",
    "description": "Check whether Slovak IČ DPH (SK + 10 digits) values are in the list of registered VAT payers of the Financial Administration of the SR. valid = the IČ DPH exists; vatPayer = the holder is a VAT payer (§4, §4b, §5), false for persons only identified for VAT (§7, §7a); registrationType = the paragraph. Not a VIES check: other EU VAT IDs always come back invalid.",
    "input_schema": {
      "type": "object",
      "properties": {
        "vat_id": {
          "type": "array",
          "items": { "type": "string" },
          "minItems": 1,
          "maxItems": 100,
          "description": "IČ DPH, e.g. \"SK2020317068\". Spaces and case do not matter."
        }
      },
      "required": ["vat_id"]
    }
  },
  {
    "name": "rpo_vat_id_by_ico",
    "description": "Find the IČ DPH of Slovak companies by IČO in the list of registered VAT payers. vatId = null means the IČO has no IČ DPH; vatPayer tells whether it is a VAT payer (false for §7/§7a, only identified for VAT); registrationType is the paragraph of the VAT Act.",
    "input_schema": {
      "type": "object",
      "properties": {
        "ico": {
          "type": "array",
          "items": { "type": "string", "pattern": "^[0-9]{8}$" },
          "minItems": 1,
          "maxItems": 100,
          "description": "IČO as 8 digits, left-padded with zeros."
        }
      },
      "required": ["ico"]
    }
  }
]
```

Mapping: `rpo_search_by_ico` → `GET /search` with one `identifier` per item;
`rpo_check_vat_id` → `GET /vat` with one `vatId` per item; `rpo_vat_id_by_ico` → `GET /vat`
with one `identifier` per item.

### Minimal client (Python)

```python
import os
import requests

BASE = "https://rpo.webygroup.sk/rpo/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['RPO_TOKEN']}"}


def normalize_ico(value: str) -> str:
    digits = "".join(ch for ch in value if not ch.isspace())
    if not digits.isdigit() or len(digits) > 8:
        raise ValueError(f"not an IČO: {value!r}")
    return digits.zfill(8)


def search(icos: list[str]) -> dict[str, list[dict]]:
    """Records per IČO; always returns a dict, whatever the number of IČO."""
    icos = list(dict.fromkeys(normalize_ico(i) for i in icos))
    r = requests.get(f"{BASE}/search", params=[("identifier", i) for i in icos],
                     headers=HEADERS, timeout=20)
    r.raise_for_status()
    results = r.json()["results"]
    return {icos[0]: results} if isinstance(results, list) else results


def check_vat(vat_ids: list[str]) -> list[dict]:
    r = requests.get(f"{BASE}/vat", params=[("vatId", v) for v in vat_ids],
                     headers=HEADERS, timeout=20)
    r.raise_for_status()
    return r.json()["results"]
```
