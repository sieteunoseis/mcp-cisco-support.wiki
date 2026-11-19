# MCP Prompts

Six prompts that turn a common task into a plan using the server's tools. Where a prompt accepts `serial_number`, the model starts with `device_lookup` to find the product.

## `cisco-incident-investigation`

Investigate Cisco bugs related to specific incident symptoms and errors. Provide either product OR serial_number.

| Argument | Notes |
|---|---|
| `symptom` | **required**. The error message, symptom, or behavior observed during the incident |
| `product` | Cisco product experiencing the issue (e.g., "Cisco ASR 1000", "Cisco Catalyst 9200"). Either this OR serial_number is required. |
| `serial_number` | Serial number of device experiencing the issue (e.g., "SAL09232Q0Z"). Either this OR product is required. Will automatically look up product details. |
| `severity` | Incident severity level (1=Critical, 2=High, 3=Medium) |
| `software_version` | Current software version if known (e.g., "17.5.2") |

## `cisco-upgrade-planning`

Research known issues and bugs before upgrading Cisco software or hardware. Provide either product OR serial_number.

| Argument | Notes |
|---|---|
| `current_version` | **required**. Current software version (e.g., "17.5.1") |
| `target_version` | **required**. Target upgrade version (e.g., "17.5.5") |
| `product` | Cisco product being upgraded (e.g., "Cisco ASR 9000 Series"). Either this OR serial_number is required. |
| `serial_number` | Serial number of device being upgraded (e.g., "SAL09232Q0Z"). Either this OR product is required. Will automatically look up product details. |
| `environment` | Environment type (production, staging, lab) |

## `cisco-security-advisory`

Research security-related bugs and vulnerabilities for Cisco products. Provide either product OR serial_number.

| Argument | Notes |
|---|---|
| `product` | Cisco product to check for security issues. Either this OR serial_number is required. |
| `serial_number` | Serial number of device to check for security issues (e.g., "SAL09232Q0Z"). Either this OR product is required. Will automatically look up product details. |
| `software_version` | Software version to check |
| `security_focus` | Specific security concern (CVE, vulnerability type, etc.) |

## `cisco-known-issues`

Known open bugs (worst first) and security advisories for a Cisco product or release, e.g. before a change or maintenance window. Provide product OR serial_number.

| Argument | Notes |
|---|---|
| `product` | Cisco product to check. Either this OR serial_number is required. |
| `serial_number` | Serial number of device to check (e.g., "SAL09232Q0Z"). Either this OR product is required. Will automatically look up product details. |
| `software_version` | Software release to check (e.g. "17.9.4"). Without it, searches by product keyword. |
| `max_severity` | Include severities 1..max_severity (default 3) |
| `issue_type` | Type of issues to focus on (performance, stability, features) |

## `cisco-case-investigation`

Investigate support cases and related information using Case API tools

| Argument | Notes |
|---|---|
| `case_id` | Specific case ID to investigate (optional) |
| `contract_id` | Contract ID to search cases for (optional) |
| `user_id` | User ID to search cases for (optional) |
| `status` | Case status to filter by (Open, Closed, etc.) |

## `cisco-lifecycle-planning`

End-of-life dates, migration products and contract coverage for products, serial numbers, software releases or an announcement date range

| Argument | Notes |
|---|---|
| `product_ids` | Product IDs to check (comma-separated, e.g., "WS-C3560-48PS-S,WS-C2960-24TC-L") |
| `serial_numbers` | Serial numbers to check (comma-separated) |
| `software_releases` | Software releases to check, as "version,OS" pairs separated by ";" (e.g. "15.4(3)M,IOS") |
| `date_range_start` | Start date for EoX announcements (YYYY-MM-DD) |
| `date_range_end` | End date for lifecycle search (YYYY-MM-DD) |

