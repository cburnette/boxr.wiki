## 🧭 API Endpoint Coverage

**Legend**

| Icon | Meaning |
| :--: | :-- |
| ✅ | Fully implemented |
| ⚠️ | Partially implemented |
| ⛔️ | Not implemented |

---


### 🧩 Summary

| Category | Status |
| :-- | :--: |
| Archives | ⛔️ |
| Authorization | ✅ |
| Box Doc Gen | ⛔️ |
| Box Doc Gen Templates | ⛔️ |
| Folders | ✅ |
| Files | ✅ |
| Downloads & Uploads | ⚠️ |
| Advanced Files & Folders | ✅ |
| Trash | ✅ |
| Metadata | ⚠️ |
| Automation & Events | ⚠️ |
| Collaborations | ⚠️ |
| Users & Groups | ⚠️ |
| Governance | ⛔️ |
| Security & Compliance | ⚠️ |
| Multi Zones | ⛔️ |

---

<details>
<summary><b>📦 Authorization — ✅</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Authorize a user | ✅ |
| POST | Request an access token | ✅ |
| POST | Revoke an access token | ✅ |

</details>

---

<details>
<summary><b>📁 Folders — ✅</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Get folder information | ✅ |
| GET | Get items in folder | ✅ |
| POST | Create a folder | ✅ |
| POST | Copy a folder | ✅ |
| PUT | Update a folder | ✅ |
| DELETE | Delete a folder | ✅ |

</details>

---

<details>
<summary><b>📄 Files — ✅</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Get file information | ✅ |
| GET | Get a file thumbnail | ✅ |
| POST | Copy a file | ✅ |
| PUT | Update a file | ✅ |
| DELETE | Delete a file | ✅ |

</details>

---

<details>
<summary><b>⬇️ Downloads & Uploads — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Download a file | ✅ |
| OPTIONS | Preflight check | ⚠️ *(private)* |
| POST | Upload file / version | ✅ |
| ... | Other upload session endpoints | ✅ |

</details>

---

<details>
<summary><b>🧠 Advanced Files & Folders — ✅</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Search for content | ✅ |
| GET | Find item for shared link | ✅ |
| POST | Revert file version | ✅ |
| DELETE | Delete comment | ✅ |
| ... | *(and others fully supported)* | ✅ |

</details>

---

<details>
<summary><b>🗑️ Trash — ✅</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | List trashed items | ✅ |
| POST | Restore file / folder / link | ✅ |
| DELETE | Permanently delete | ✅ |

</details>

---

<details>
<summary><b>🧾 Metadata — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | List / Get metadata | ✅ |
| POST | Create metadata | ✅ |
| PUT | Update metadata | ✅ |
| DELETE | Delete metadata | ✅ |
| ... | Cascade policy endpoints | ⚠️ |

</details>

---

<details>
<summary><b>⚙️ Automation & Events — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | List all webhooks | ⚠️ |
| POST | Create webhook | ⚠️ |
| GET | User and enterprise events | ✅ |
| ... | Task endpoints | ✅ |

</details>

---

<details>
<summary><b>👥 Collaborations — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Get collaboration | ✅ |
| POST | Create collaboration | ✅ |
| GET | List whitelist entries | ⚠️ |
| ... | Whitelist exemptions | ⚠️ |

</details>

---

<details>
<summary><b>🧑‍💼 Users & Groups — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | List enterprise users | ✅ |
| POST | Create user / group | ✅ |
| GET | Get user avatar | ⚠️ |
| POST | Invite user | ⚠️ |
| PUT | Transfer owned folders | ✅ |

</details>

---

<details>
<summary><b>⚖️ Governance — ⛔️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Legal hold policies | ⚠️ |
| POST | Create retention policy | ⚠️ |
| ... | *(Governance APIs partially planned)* | ⛔️ |

</details>

---

<details>
<summary><b>🛡️ Security & Compliance — ⚠️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Device pins | ⚠️ |
| GET | Terms of service | ⚠️ |
| GET | File / folder watermark | ✅ |

</details>

---

<details>
<summary><b>🌍 Multi Zones — ⛔️</b></summary>

| Method | Endpoint | Status |
| :-- | :-- | :--: |
| GET | Storage policies | ⚠️ |
| POST | Assign storage policy | ⚠️ |
| ... | *(Multi-zone APIs planned)* | ⛔️ |

</details>

---
