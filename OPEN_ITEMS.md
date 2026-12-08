# Open items

This file lists the information that the guides do not have yet. When the information is in the guides, remove the item. The `<!-- TODO -->` comments in `docs/` show the location for each item.

## Both sites

| # | Missing | Goes to |
|---|---|---|
| 1 | Name and content of the Thursday meeting, calendar invitation for new members | `essen.md`, `tum.md` |
| 2 | Roles and email addresses of Lisa Adams and Cosmin Bercea | `tum.md`, `essen.md` |
| 3 | Recipient of the personal information form, and whether TUM members need it | `forms/personal-information.md` |
| 4 | Who sends Slack invitations | `essen.md`, `tum.md` |
| 5 | Affiliation rules for publications per employer and site | new section or reference page |
| 6 | Code hosting (GitHub organisation, GitLab) and backup rules | new reference page |
| 6a | Official form for staff ID cards and keys (UME or DKFZ) that replaces the lab form | `forms/personal-information.md` |
| 6b | Roxtra file IDs come from the IKIM onboarding document. Make sure that they are current (UME network) | `forms/index.md`, `reference/employers.md` |
| 6c | Direct link to the EGYM Wellpass registration in the DKFZ intranet | `reference/employers.md` |

## Essen

| # | Missing | Goes to |
|---|---|---|
| 7 | Office location, building access, keys, first-day logistics | `essen.md` |
| 8 | UME HR contact person for the department (Dez. 01.1) and who signs UME leave and travel applications | `essen.md`, `reference/employers.md` |
| 9 | Compute and storage in Essen (status of the DGX B300, shared storage for datasets). Kubeflow notebooks are in `reference/ikim-gpus.md` | `essen.md` |
| 9a | Kubeflow: dashboard login method, who gives access, network or VPN rules, GPU models behind the MIG options, ticket system | `reference/ikim-gpus.md` |
| 10 | Which IKIM tools the group uses (Mattermost, Asana, KITE, gitlab.uk-essen.de) | `reference/essen-it.md` |
| 11 | DKFZ leave and sickness reporting for the department, link to the DKFZ training portal | `reference/employers.md` |
| 12 | Bahnportal contact. The PhD guide names Nathalie Waibel and Kostenträger 1030000230, a Slack message of 8 Sep 2026 names Kerstin Gschwender and cost centre WT03 | `reference/dkfz-travel.md` |
| 13 | Whether UDE contracts occur and which processes apply | `reference/employers.md` |
| 13a | Whether SSH to the UME servers operates through the Check Point VPN, and the hostnames | `reference/essen-it.md` |

## TUM

| # | Missing | Goes to |
|---|---|---|
| 14 | HR and IT onboarding at TUM Klinikum and TUM (accounts, email, contacts) | `tum.md`, `reference/employers.md` |
| 15 | VPN and remote access route | `tum.md` |
| 16 | GPU server accounts, hostnames, GPU counts, scheduling rules | `reference/tum-compute.md` |
| 17 | Who invites to the NHR@FAU project | `tum.md` |
| 18 | Business travel, purchasing, leave, sickness and mandatory training at TUM | `reference/employers.md` |
| 19 | Office location and first-day logistics | `tum.md` |

## Repository

| # | Decision | Notes |
|---|---|---|
| 20 | GitHub plan | Private Pages need GitHub Enterprise Cloud. Without it, keep `PAGES_ENABLED` unset and use the Word files. |
| 21 | Internal IP addresses in the docs | Currently included for RadCat and the TUM endpoints. Acceptable only with private Pages. |
