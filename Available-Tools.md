# Available Tools

All tools are read-only. Common arguments:

- `response_format`: `concise` (default) or `detailed`.
- `page`: page number; list results include `paging: { page, total_records, last_page, next_page }`.

Empty results include a `hint`. Tools for Cisco APIs your credentials aren't entitled to return "access denied (403) … not entitled to the X API".

## `bug_get`

Get Cisco bug (CDETS) details by ID, e.g. CSCwh87343. Up to 5 IDs.

| Argument | Type | Notes |
|---|---|---|
| `bug_ids` | string | **required**. Comma-separated bug IDs (max 5), e.g. "CSCwh87343,CSCvi12345" |

## `bug_search`

Search Cisco bugs by exactly one of keyword, product_id, product_series or product_name. With releases, returns bugs affecting (or fixed in) those releases. Pass several severities to search them in one call.

| Argument | Type | Notes |
|---|---|---|
| `keyword` | string | Keyword(s) in the headline/description (max 50 chars) |
| `product_id` | string | Base product ID, e.g. "C9300-48P" or "ISR4431" |
| `product_series` | string | Full series name, e.g. "Cisco Catalyst 9300 Series Switches" |
| `product_name` | string | Exact product name, e.g. "Cisco Unified Communications Manager (CallManager)" |
| `releases` | string | Comma-separated releases, e.g. "17.9.4,17.12.3" (leading zeros are removed). A train such as "17.9" searches the whole train. Required with product_series/product_name |
| `os_type` | `ios` `iosxe` `nxos` `asa` `ftd` `fxos` `fmc` `aci` | Optional OS of the releases (e.g. iosxe). With a train like "17.9", lets the server offer the exact releases |
| `release_match` | `affected` `fixed` | Match bugs affecting the releases (default) or fixed in them. "fixed" works with product_series/product_name. default `affected` |
| `severity` | array of `1` `2` `3` `4` `5` `6` | Severities to include, e.g. ["1","2","3"]. Omit for all |
| `status` | `O` `F` `T` | O = open, F = fixed, T = terminated |
| `modified_date` | `1` `2` `3` `4` `5` | Last modified: 1 = week, 2 = 30 days, 3 = 6 months, 4 = year, 5 = all. default `5` |
| `sort_by` | `status` `modified_date` `severity` `support_case_count` `modified_date_earliest` |  |

## `psirt_get`

Get Cisco PSIRT security advisories by exactly one of advisory_id, cve or bug_id.

| Argument | Type | Notes |
|---|---|---|
| `advisory_id` | string | e.g. "cisco-sa-iosxe-webui-privesc-j22SaA4z" |
| `cve` | string | e.g. "CVE-2023-20198" |
| `bug_id` | string | e.g. "CSCwh87343" |

## `psirt_search`

Find Cisco security advisories. Use os_type + version to answer "is this software version vulnerable?" (returns advisories affecting that release with first fixed releases). Other modes: product, severity, year, latest, or a first-published date range.

| Argument | Type | Notes |
|---|---|---|
| `os_type` | `ios` `iosxe` `nxos` `asa` `ftd` `fxos` `fmc` `aci` | Operating system, used with version |
| `version` | string | Release for os_type, e.g. "17.9.4" or "17.15.4b" |
| `product` | string | Product name to match, e.g. "Cisco Unified Communications Manager" |
| `severity` | `critical` `high` `medium` `low` `informational` |  |
| `year` | integer | Publication year. min 1995 |
| `latest` | integer | Most recent N advisories. min 1. max 100 |
| `first_published_from` | string | YYYY-MM-DD, with first_published_to |
| `first_published_to` | string | YYYY-MM-DD |
| `page_size` | integer | default `10`. min 1. max 100 |

## `eox_get`

End-of-sale / end-of-support dates by exactly one of product_ids, serial_numbers, software_releases, or an announcement date range (start_date + end_date).

| Argument | Type | Notes |
|---|---|---|
| `product_ids` | string | Comma-separated product IDs (max 20), e.g. "VG224,C9300-48P" |
| `serial_numbers` | string | Comma-separated serial numbers (max 20) |
| `software_releases` | string | Semicolon-separated "version,OS" pairs (max 20), e.g. "15.4(3)M,IOS;17.9.4,IOS-XE" |
| `start_date` | string | YYYY-MM-DD, EoX announcements from this date |
| `end_date` | string | YYYY-MM-DD |
| `page_size` | integer | Records per page for software_releases and date lookups. default `20`. min 1. max 100 |

## `device_lookup`

For each serial number: contract coverage and warranty, product details, and end-of-life dates, in one call. Up to 20 serials.

| Argument | Type | Notes |
|---|---|---|
| `serial_numbers` | string | **required**. Comma-separated serial numbers (max 20), e.g. "FJC29161RHS,FTX1917AJJU" |
| `include` | array of `coverage` `product` `eox` | Sections to include (default: all) |

## `product_get`

Product name, series, category and support page for product IDs. include_mdf adds the MDF (Cisco software download tree) names used by software_get.

| Argument | Type | Notes |
|---|---|---|
| `product_ids` | string | **required**. Comma-separated product IDs (max 5), e.g. "C9300-48P,ISR4431/K9" |
| `include_mdf` | boolean | default `false` |

## `software_get`

Cisco suggested software for products. view: "suggested" (Cisco-recommended releases, default), "releases" (latest releases), or "compatible" (releases compatible with one product, optionally from current_release).

| Argument | Type | Notes |
|---|---|---|
| `product_ids` | string | Comma-separated product IDs (max 10; 1 for compatible), e.g. "C9300-48P" |
| `mdf_ids` | string | Comma-separated MDF IDs (from product_get include_mdf or a previous software_get) |
| `view` | `suggested` `releases` `compatible` | default `suggested` |
| `current_release` | string | compatible view: the release running today |
| `current_image` | string | compatible view: the image file running today |

## `case_get`

Get Cisco TAC support cases by number. response_format "detailed" adds notes, owner and contact (one API call per case).

| Argument | Type | Notes |
|---|---|---|
| `case_ids` | string | **required**. Comma-separated case numbers (max 30), e.g. "701311380" |

## `case_search`

Find Cisco TAC cases by exactly one of contract_ids or user_ids. Cisco returns at most 90 days per search.

| Argument | Type | Notes |
|---|---|---|
| `contract_ids` | string | Comma-separated contract numbers (max 10) |
| `user_ids` | string | Comma-separated Cisco.com user IDs (max 10) |
| `status_flag` | `O` `C` | O = open, C = closed (default: both) |
| `date_created_from` | string | UTC, e.g. 2026-09-01T00:00:00Z |
| `date_created_to` | string | UTC, e.g. 2026-11-18T23:59:59Z |
| `sort_by` | `STATUS` `UPDATED_DATE` | default `UPDATED_DATE` |

## `rma_get`

Get a Cisco RMA (return) by rma_number, or list RMAs for a Cisco.com user_id (optionally filtered by date and status).

| Argument | Type | Notes |
|---|---|---|
| `rma_number` | string | e.g. "804891407" |
| `user_id` | string | Cisco.com user ID |
| `from_date` | string | user_id search: YYYY-MM-DD (max 90-day range) |
| `to_date` | string | user_id search: YYYY-MM-DD |
| `status` | `open` `booked` `hold` `closed` `cancelled` |  |

## `assess_upgrade`

Compare a current and target release for a product: open bugs on each, bugs the target fixes, and (with os_type) security advisories fixed, remaining and new; plus hardware end-of-life. Without target_version, uses Cisco's suggested release.

| Argument | Type | Notes |
|---|---|---|
| `product_id` | string | **required**. Base product ID, e.g. "C9300-48P" |
| `current_version` | string | **required**. Release running today, e.g. "17.9.4" |
| `target_version` | string | Release to evaluate (default: Cisco suggested release) |
| `os_type` | `ios` `iosxe` `nxos` `asa` `ftd` `fxos` `fmc` `aci` | OS for the security advisory comparison, e.g. "iosxe" |
| `max_severity` | integer | Include open bugs of severity 1..max_severity. default `3`. min 1. max 6 |

## Examples

```jsonc
bug_search   { "keyword": "memory leak", "severity": ["1", "2"], "status": "O" }
bug_search   { "product_id": "C9300-48P", "releases": "17.15.4b", "status": "O" }
bug_search   { "product_series": "Cisco Catalyst 9200 Series Switches", "releases": "17.9.5", "release_match": "fixed" }
psirt_search { "os_type": "iosxe", "version": "17.9.4" }        // is this release vulnerable?
assess_upgrade { "product_id": "C9300-48P", "current_version": "17.15.4b", "os_type": "iosxe" }
device_lookup  { "serial_numbers": "FJC29161RHS,FJC29161H2U" }
eox_get      { "software_releases": "15.4(3)M,IOS" }
software_get { "product_ids": "ISR4431/K9", "view": "compatible", "current_release": "17.9.4" }
case_get     { "case_ids": "700000001", "response_format": "detailed" }
```

## Exact releases

If a release is partial ("17", "17.9") where Cisco needs an exact one (`psirt_search`, `assess_upgrade`), or Cisco doesn't know it, the server asks the user to pick from Cisco's known releases: the train first when there are many, then the release. `bug_search` with `os_type` treats a train as valid, so it offers the exact releases but lets the user keep the train. Clients without elicitation get the candidates in the result (`needs_exact_release`, or a `release_hint` on train results) and the model asks instead.

## Tips

- Product IDs: use the base PID (`ISR4431`, `C9300-48P`). IDs with a slash (`ISR4431/K9`) work too.
- `bug_search` takes one of `keyword`, `product_id`, `product_series`, `product_name`. Series and name searches need `releases`.
- Release strings follow Cisco's format (`17.9.4a`, `12.5(1)SU3`); leading zeros are removed (`17.09.04` → `17.9.4`).
- Cisco rate-limits per second; the server retries with backoff.
