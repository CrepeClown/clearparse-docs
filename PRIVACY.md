# Privacy Policy — ClearParse (Doc Hygiene & Freshness for Confluence)

**Effective Date:** December 17, 2026

ClearParse ("we", "our") builds Atlassian Forge applications that run **100% on Atlassian Cloud infrastructure** ("Runs on Atlassian").

## 1. Data Handling & Zero External Egress
- **Doc Hygiene & Freshness** executes exclusively within Atlassian's Forge runtime and stores app configuration and page verification timestamps solely in **Atlassian Forge Key-Value Storage (KVS)** inside your Atlassian Cloud boundary.
- **No external servers:** We do not transmit, copy, log, or store any Confluence page content, user names, emails, or workspace data on any third-party or external servers.

## 2. Data Stored Inside Atlassian Forge Storage
To provide documentation freshness tracking, the app stores only:
- Space-level configuration (stale threshold in days).
- Confluence page IDs and manual verification timestamps (`verifiedAt`).
- Weekly space health summary counts (total pages, stale count, health percentage).

## 3. Data Deletion
All stored data resides within your Atlassian Forge app storage and is automatically removed upon uninstallation in accordance with Atlassian Forge data retention policies.

## 4. Contact
For privacy or support inquiries, please open an issue on our public support page or contact ClearParse via our Atlassian Marketplace listing.
