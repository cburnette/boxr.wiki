
**Category Indicators:**
✅ - fully implemented
⚠️  - partially implemented
⛔️ - not implemented

|Box | Boxr Gem |
| - | --- |
|**Authorization** | ✅ |
| GET Authorize a user | ✅|
| POST Request an access token | ✅ |
| POST Revoke an access token | ✅|
|**Folders** | ✅ |
| GET Get folder information | ✅|
| GET Get items in folder | ✅ |
| POST Create a folder | ✅ |
| POST Copy a folder | ✅ |
| PUT Update a folder | ✅ |
| DEL Delete a folder | ✅ |
|**Files** | ✅ |
| GET Get file information | ✅ |
| GET Get a file thumbnail | ✅ |
| POST Copy a file | ✅ |
| PUT Update a file | ✅ |
| DEL Delete a file | ✅ |
|**Downloads & Uploads** | ⚠️ |
| GET Download a file | ✅ |
| OPTS Preflight check | ⚠️ (private)|
| POST Upload a file version | ✅ |
| POST Upload a file | ✅ |
| GET Get upload session | ✅ |
| GET List parts | ✅ |
| POST Create upload session | ✅ |
| POST Create upload session for existing file | ✅ |
| POST Commit upload session | ✅ |
| PUT Upload a part | ✅ |
| DEL Abort upload session | ✅ |
|**Advanced Files & Folders** | ✅ |
| GET Search for content | ✅ |
| GET Find item for shared link | ✅ |
| GET List all file versions | ✅ |
| GET Get a file version | ✅ |
| POST Revert file version | ✅ |
| DEL Delete file version | ✅ |
| GET List a file's comments | ✅ |
| GET Get comment | ✅ |
| POST Create comment | ✅ |
| PUT Update comment | ✅ |
| DEL Delete comment | ✅ |
| GET List all collections | ✅ |
| GET List collection items | ✅ |
| GET Get web link | ✅ |
| POST Create web link | ✅ |
| PUT Update web link | ✅ |
| DEL Delete web link | ✅ |
|**Trash** | ⚠️ |
| GET List trashed items | ✅ |
| GET Get trashed file | ✅ |
| POST Restore file | ✅ |
| DEL Permanently delete file | ✅ |
| GET Get trashed folder | ✅ |
| POST Restore folder | ✅ |
| DEL Permanently delete folder | ✅ |
| GET Get trashed web link | ⚠️ |
| POST Restore web link | ⚠️ |
| DEL Permanently delete web link | ⚠️ |
|**Metadata** | ⚠️ |
| GET List file's metadata | ✅ |
| GET Get specific file metadata | ✅ |
| POST Create metadata on file | ✅ |
| PUT Update file metadata | ✅ |
| DEL Delete file metadata | ✅ |
| GET List folder's metadata | ✅ |
| GET Get specific folder metadata | ✅ |
| POST Create metadata on folder | ✅ |
| PUT Update folder metadata | ✅ |
| DEL Delete folder metadata | ✅ |
| GET Get template by name | ✅ |
| GET Get a template by ID | ⚠️ |
| GET List enterprise templates | ✅ |
| POST Create metadata template | ✅ |
| PUT Update metadata template | ✅ |
| DEL Delete metadata template | ✅ |
| GET List cascade policies | ⚠️ |
| GET Get cascade policy | ⚠️ |
| POST Create cascade policy | ⚠️ |
| POST Force apply cascade policy | ⚠️ |
| DEL Delete cascade policy | ⚠️ |
|**Automation & Events** | ⚠️ |
| PUT Update skill invocation | ⚠️ |
| GET List all webhooks | ⚠️ |
| GET Get webhook | ⚠️ |
| POST Create webhook | ⚠️ |
| PUT Update webhook | ⚠️ |
| DEL Delete webhook | ⚠️ |
| GET Get user and enterprise events | ✅ |
| OPTS Get a long poll endpoint | ⚠️ |
| GET List recent items | ⚠️ |
| GET Get file tasks | ✅ |
| GET Get task | ✅ |
| POST Create task | ✅ |
| PUT Update task | ✅ |
| DEL Delete task | ✅ |
| GET List task's assignments | ✅ |
| GET Get task assignment | ✅ |
| POST Assign task | ✅ |
| PUT Update task assignment | ✅ |
| DEL Unassign task | ✅ |
|**Collaborations** | ⚠️ |
| GET Get collaboration | ✅ |
| GET List pending collaborations | ✅ |
| POST Create collaboration | ✅
| PUT Update collaboration | ✅ |
| DEL Delete collaboration | ✅ |
| GET Get file collaborations | ✅ |
| GET Get folder collaborations | ✅ |
| GET List group's collaborations | ✅|
| GET List whitelist entries | ⚠️ |
| GET Get whitelist entry | ⚠️ |
| POST Create whitelist entry | ⚠️ |
| DEL Delete whitelist entry | ⚠️ |
| GET List whitelist exemptions | ⚠️ |
| GET Get whitelist exemption | ⚠️ |
| POST Create whitelist exemption | ⚠️ |
| DEL Remove whitelist exemption | ⚠️ |
|**Users & Groups** | ⚠️ |
| GET List enterprise users | ✅ |
| GET Get authenticated user | ✅ |
| GET Get user | ✅ |
| POST Create user | ✅ |
| PUT Update user | ✅ |
| DEL Delete user | ✅ |
| GET List enterprise groups | ✅ |
| GET Get group | ✅ |
| POST Create group | ✅ |
| PUT Update group | ✅ |
| DEL Delete group | ✅ |
| GET List user's groups | ✅ |
| GET List group's members | ✅ |
| GET Get group membership | ✅ |
| POST Add user to group | ✅ |
| PUT Update user's membership | ✅ |
| DEL Remove user from group | ✅ |
| GET Get user avatar | ⚠️ |
| GET List user's email aliases | ✅ |
| POST Create email alias | ✅ |
| DEL Remove email alias | ✅ |
| GET Get user invite status | ⚠️ |
| POST Invite user | ⚠️ |
| PUT Transfer owned folders | ✅ |
|**Governance** | ⛔️ |
| GET List all legal hold policies | ⚠️ |
| GET Get legal hold policy | ⚠️ |
| POST Create legal hold policy | ⚠️ |
| PUT Update legal hold policy | ⚠️ |
| DEL Delete legal hold policy | ⚠️ |
| GET List policy's assignments | ⚠️ |
| GET Get policy assignment | ⚠️ |
| POST Assign legal hold policy | ⚠️ |
| DEL Unassign legal hold policy | ⚠️ |
| GET Inspect legal hold on file | ⚠️ |
| GET List legal holds for policy | ⚠️ |
| GET List retention policies | ⚠️ |
| GET Get retention policy | ⚠️ |
| POST Create retention policy | ⚠️ |
| PUT Update retention policy | ⚠️ |
| GET List policy's assignments | ⚠️ |
| GET Get policy assignment | ⚠️ |
| POST Assign retention policy | ⚠️ |
| GET Get retention for file | ⚠️ |
| GET List retentions on files | ⚠️ |
|**Security & Compliance** | ⚠️ |
| GET Get device pin | ⚠️ |
| GET List enterprise device pins | ⚠️ |
| DEL Delete device pin | ⚠️ |
| GET List terms of services | ⚠️ |
| GET Get terms of service | ⚠️ |
| POST Create terms of service | ⚠️ |
| PUT Update terms of service | ⚠️ |
| GET List ToS user statuses | ⚠️ |
| POST Set status for new user | ⚠️ |
| PUT Set status for existing user | ⚠️ |
| GET Get file watermark | ✅ |
| PUT Apply watermark to file | ✅ |
| DEL Remove file watermark | ✅ |
| GET Get folder watermark | ✅ |
| PUT Apply watermark to folder | ✅ |
| DEL Remove folder watermark | ✅ |
|**Multi Zones** | ⛔️ |
| GET List storage policies | ⚠️ |
| GET Get storage policy | ⚠️ |
| GET List policy assignments | ⚠️ |
| GET Get policy assignment | ⚠️ |
| POST Assign storage policy | ⚠️ |
| PUT Update policy assignment | ⚠️ |
| DEL Unassign storage policy | ⚠️ |
