# VOMLabs Licensing Guide

This document describes how licensing works across VOMLabs repositories.

---

## License Policy

| Repository Type | License | Why |
| :-------------- | :------ | :-- |
| **Private** | All Rights Reserved (ARR) | Internal projects not intended for public use or redistribution. As an external visitor, you will rarely encounter these. |
| **Public (default)** | GPLv3 | Code is free to use, modify, and redistribute — but derivative works must remain open-source under GPLv3 |
| **Public (select)** | Apache 2.0 | Used when permissive licensing is needed (libraries, APIs, integrations) |

---

## Guidelines

- **Private repositories** always use ARR. Do not add open-source licenses to private repos.
- **Public repositories** default to GPLv3. Use Apache 2.0 or another license only if a maintainer specifically requests it and approves it.
- The copyright notice must be preserved in all licensed works.

---

## Checklist Before Creating a Repository

- [ ] Private repository — use **ARR**
- [ ] Public repository — use **GPLv3** by default; use **Apache 2.0** only with maintainer approval
- [ ] License file is present in the repository root
- [ ] Copyright notice is included in the license file
