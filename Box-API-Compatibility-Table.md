**Category Indicators:**
✅ - fully implemented
⚠️  - partially implemented
⛔️ - not implemented

|[Box API](https://developer.box.com/en/reference/) | Boxr |
| - | --- |
|**Authorization** ✅ |
| GET Authorize a user | [Boxr::oauth_url](https://github.com/cburnette/boxr/blob/master/lib/boxr/auth.rb#L7)|
| POST Request an access token | [Boxr::get_tokens](https://github.com/cburnette/boxr/blob/master/lib/boxr/auth.rb#L18) |
| POST Revoke an access token | [Boxr::revoke_tokens](https://github.com/cburnette/boxr/blob/master/lib/boxr/auth.rb#L51)|
|**Folders** ✅ |
| GET Get folder information | [#folder_from_path](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L4)|
| GET Get items in folder | [#folder_items](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L29) |
| POST Create a folder | [#create_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L48) |
| POST Copy a folder | [#copy_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L94) |
| PUT Update a folder | [#update_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L58) |
| DEL Delete a folder | [#delete_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L85) |
|**Files** ✅ |
| GET Get file information | [#file_from_path](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L4) |
| GET Get a file thumbnail | [#thumbnail](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L201) |
| POST Copy a file | [#copy_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L190) |
| PUT Update a file | [#update_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L38) |
| DEL Delete a file | [#delete_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L174) |
|**Downloads & Uploads** ⚠️ |
| GET Download a file | [#download_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L76) |
| OPTS Preflight check | [#preflight_check](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L260) ⚠️ (private)|
| POST Upload a file version | [#upload_new_version_of_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L135) |
| POST Upload a file | [#upload_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L105) |
| GET Get upload session | [#chunked_upload_get_session](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L39) |
| GET List parts | [#chunked_upload_list_parts](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L68) |
| POST Create upload session | [#chunked_upload_create_session_new_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L4) |
| POST Create upload session for existing file | [#chunked_upload_create_session_new_version](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L22) |
| POST Commit upload session | [#chunked_upload_commit](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L78) |
| PUT Upload a part | [#chunked_upload_part](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L46) |
| DEL Abort upload session | [#chunked_upload_abort_session](https://github.com/cburnette/boxr/blob/master/lib/boxr/chunked_uploads.rb#L107) |
|**Advanced Files & Folders** ✅ |
| GET Search for content | [#search](https://github.com/cburnette/boxr/blob/master/lib/boxr/search.rb#L4) |
| GET Find item for shared link | [#shared_item](https://github.com/cburnette/boxr/blob/master/lib/boxr/shared_items.rb#L4) |
| GET List all file versions | [#versions_of_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L157) |
| GET Get a file version | [#download_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L76) |
| POST Revert file version | [#promote_old_version_of_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L164) |
| DEL Delete file version | [#delete_old_version_of_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L181) |
| GET List a file's comments | [#file_comments](https://github.com/cburnette/boxr/blob/master/lib/boxr/comments.rb#L4) |
| GET Get comment | [#comment_from_id](https://github.com/cburnette/boxr/blob/master/lib/boxr/comments.rb#L30) |
| POST Create comment | [#add_comment_to_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/comments.rb#L12) |
| PUT Update comment | [#change_comment](https://github.com/cburnette/boxr/blob/master/lib/boxr/comments.rb#L22) |
| DEL Delete comment | [#delete_comment](https://github.com/cburnette/boxr/blob/master/lib/boxr/comments.rb#L38) |
| GET List all collections | [#collections](https://github.com/cburnette/boxr/blob/master/lib/boxr/collections.rb#L4) |
| GET List collection items | [#collection_items](https://github.com/cburnette/boxr/blob/master/lib/boxr/collections.rb#L8) |
| GET Get web link | [#get_web_link](https://github.com/cburnette/boxr/blob/master/lib/boxr/web_links.rb#L20) |
| POST Create web link | [#create_web_link](https://github.com/cburnette/boxr/blob/master/lib/boxr/web_links.rb#L4) |
| PUT Update web link | [#update_web_link](https://github.com/cburnette/boxr/blob/master/lib/boxr/web_links.rb#L29) |
| DEL Delete web link | [#delete_web_link](https://github.com/cburnette/boxr/blob/master/lib/boxr/web_links.rb#L45) |
|**Trash** ⚠️ |
| GET List trashed items | [#trash](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L118) |
| GET Get trashed file | [#trashed_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L233) |
| POST Restore file | [#restore_trashed_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L250) |
| DEL Permanently delete file | [#delete_trashed_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/files.rb#L242) |
| GET Get trashed folder | [#trashed_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L132) |
| POST Restore folder | [#restore_trashed_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L148) |
| DEL Permanently delete folder | [#delete_trashed_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/folders.rb#L141) |
| GET Get trashed web link | ⚠️ |
| POST Restore web link | ⚠️ |
| DEL Permanently delete web link | ⚠️ |
|**Metadata** ⚠️ |
| GET List file's metadata | [#all_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L39) |
| GET Get specific file metadata | [#metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L18) |
| POST Create metadata on file | [#create_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L4) |
| PUT Update file metadata | [#update_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L46) |
| DEL Delete file metadata | [#delete_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L68) |
| GET List folder's metadata | [#all_folder_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L32) |
| GET Get specific folder metadata | [#folder_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L25) |
| POST Create metadata on folder | [#create_folder_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L11) |
| PUT Update folder metadata | [#update_folder_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L57) |
| DEL Delete folder metadata | [#delete_folder_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L75) |
| GET Get template by name | [#metadata_schema](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L89) |
| GET Get a template by ID | ⚠️ |
| GET List enterprise templates | [#enterprise_metadata](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L82) |
| POST Create metadata template | [#create_metadata_template](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L96) |
| PUT Update metadata template | [#]() |
| DEL Delete metadata template | [#delete_metadata_template](https://github.com/cburnette/boxr/blob/master/lib/boxr/metadata.rb#L110) |
| GET List cascade policies | ⚠️ |
| GET Get cascade policy | ⚠️ |
| POST Create cascade policy | ⚠️ |
| POST Force apply cascade policy | ⚠️ |
| DEL Delete cascade policy | ⚠️ |
|**Automation & Events** ⚠️ |
| PUT Update skill invocation | ⚠️ |
| GET List all webhooks | ⚠️ |
| GET Get webhook | ⚠️ |
| POST Create webhook | ⚠️ |
| PUT Update webhook | ⚠️ |
| DEL Delete webhook | ⚠️ |
| GET Get user and enterprise events | [boxr/events.rb](https://github.com/cburnette/boxr/blob/master/lib/boxr/events.rb) |
| OPTS Get a long poll endpoint | ⚠️ |
| GET List recent items | ⚠️ |
| GET Get file tasks | [#file_tasks](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L4) |
| GET Get task | [#task_from_id](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L24) |
| POST Create task | [#create_task](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L13) |
| PUT Update task | [#update_task](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L32) |
| DEL Delete task | [#delete_task](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L44) |
| GET List task's assignments | [#task_assignments](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L51) |
| GET Get task assignment | [#task_assignment](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L71) |
| POST Assign task | [#create_task_assignment](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L58) |
| PUT Update task assignment | [#update_task_assignment](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L85) |
| DEL Unassign task | [#delete_task_assignment](https://github.com/cburnette/boxr/blob/master/lib/boxr/tasks.rb#L78) |
|**Collaborations** ⚠️ |
| GET Get collaboration | [#collaboration](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L44) |
| GET List pending collaborations | [#pending_collaborations](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L56) |
| POST Create collaboration | [#add_collaboration](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L13)  ⚠️ (folder only) |
| PUT Update collaboration | [#edit_collaboration](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L26) |
| DEL Delete collaboration | [#remove_collaboration](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L37) |
| GET Get file collaborations | ⚠️ |
| GET Get folder collaborations | [#folder_collaborations](https://github.com/cburnette/boxr/blob/master/lib/boxr/collaborations.rb#L4) |
| GET List group's collaborations | [#group_collaborations](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L92) |
| GET List whitelist entries | ⚠️ |
| GET Get whitelist entry | ⚠️ |
| POST Create whitelist entry | ⚠️ |
| DEL Delete whitelist entry | ⚠️ |
| GET List whitelist exemptions | ⚠️ |
| GET Get whitelist exemption | ⚠️ |
| POST Create whitelist exemption | ⚠️ |
| DEL Remove whitelist exemption | ⚠️ |
|**Users & Groups** ⚠️ |
| GET List enterprise users | [#all_users](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L23) |
| GET Get authenticated user | [#current_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L4) |
| GET Get user | [#user_from_id](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L13) |
| POST Create user | [#create_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L39) |
| PUT Update user | [#update_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L68) |
| DEL Delete user | [#delete_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L100) |
| GET List enterprise groups | [#groups](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L4) |
| GET Get group | [#group_from_id](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L9) |
| POST Create group | [#create_group](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L19) |
| PUT Update group | [#update_group](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L25) |
| DEL Delete group | [#delete_group](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L35) |
| GET List user's groups | [#group_memberships_for_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L48) |
| GET List group's members | [#group_memberships](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L42) |
| GET Get group membership | [#group_membership_from_id](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L59) |
| POST Add user to group | [#add_user_to_group](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L67) |
| PUT Update user's membership | [#update_group_membership](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L77) |
| DEL Remove user from group | [#delete_group_membership](https://github.com/cburnette/boxr/blob/master/lib/boxr/groups.rb#L85) |
| GET Get user avatar | ⚠️ |
| GET List user's email aliases | [#email_aliases_for_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L123) |
| POST Create email alias | [#add_email_alias_for_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L131) |
| DEL Remove email alias | [#remove_email_alias_for_user](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L140) |
| GET Get user invite status | ⚠️ |
| POST Invite user | ⚠️ |
| PUT Transfer owned folders | [#move_users_folders](https://github.com/cburnette/boxr/blob/master/lib/boxr/users.rb#L112) |
|**Governance** ⛔️ |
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
|**Security & Compliance** ⚠️ |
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
| GET Get file watermark | [#get_watermark_on_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L4) |
| PUT Apply watermark to file | [#apply_watermark_on_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L13) |
| DEL Remove file watermark | [#remove_watermark_on_file](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L25) |
| GET Get folder watermark | [#get_watermark_on_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L34) |
| PUT Apply watermark to folder | [#apply_watermark_on_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L43) |
| DEL Remove folder watermark | [#remove_watermark_on_folder](https://github.com/cburnette/boxr/blob/master/lib/boxr/watermarking.rb#L55) |
|**Multi Zones** ⛔️ |
| GET List storage policies | ⚠️ |
| GET Get storage policy | ⚠️ |
| GET List policy assignments | ⚠️ |
| GET Get policy assignment | ⚠️ |
| POST Assign storage policy | ⚠️ |
| PUT Update policy assignment | ⚠️ |
| DEL Unassign storage policy | ⚠️ |
