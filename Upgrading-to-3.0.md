# Upgrading to 3.0

3.0.0 replaces 58 tools with 12. Calling an old name returns an error naming its replacement.

| 2.x tools | 3.0 tool |
|-----------|----------|
| `get_bug_details` | `bug_get` |
| `search_bugs_by_*` (7), `multi_severity_search`, `progressive_bug_search` | `bug_search` |
| `compare_software_versions`, `comprehensive_analysis` | `assess_upgrade` |
| `get_security_advisory_by_id` / `_by_cve` / `_by_bug_id` | `psirt_get` |
| `get_all_/latest_/_by_severity/_by_year/_by_first_published` advisories | `psirt_search` |
| `get_eox_by_*` (4) | `eox_get` |
| `get_coverage_*` (3), `get_product_info_by_serial_numbers` | `device_lookup` |
| `get_product_info_by_product_ids`, `get_product_mdf_info_by_product_ids`, `product_name_resolver` | `product_get` |
| `get_software_*`, `get_compatible_software_*` (6) | `software_get` |
| `get_case_details`, `get_case_summary` | `case_get` |
| `search_cases_by_contract`, `search_cases_by_user` | `case_search` |
| `get_rma_details`, `get_rmas_by_user` | `rma_get` |

**Removed**

- `SUPPORT_API`: all tools are always listed (a warning is printed if it's set). Tools for APIs your key isn't entitled to return a clear 403 error.
- Smart Bonding API, the sampling "AI" tools, `smart_search_strategy`, `search_rmas_by_serial`, `get_coverage_summary_by_instance`.
- Legacy HTTP+SSE transport (`/sse`, `/messages`): use `POST /mcp` (Streamable HTTP). HTTP mode is stateless, with no session IDs.
- Built-in OAuth 2.1 server (removed in 2.0.0): use bearer tokens; external IdP support is tracked in [#14](https://github.com/sieteunoseis/mcp-cisco-support/issues/14).
- Prompts `cisco-high-severity-search`, `cisco-maintenance-prep` (→ `cisco-known-issues`), `cisco-eox-research` (→ `cisco-lifecycle-planning`), `cisco-smart-search`, `cisco-interactive-search`.
- Resources: product autocomplete (`CISCO_WEB_COOKIE`) and the "recent bugs" resources.
- `?token=` query-string auth: send `Authorization: Bearer <token>`.

**Changed**

- Node.js 20+.
- Output is concise by default (`response_format: "detailed"` for more). `DISABLE_TOON_FORMAT` is now `DISABLE_GCF_FORMAT` (the old name still works).
- HTTP binds `127.0.0.1` unless `HOST` is set (the Docker image sets `0.0.0.0`).
