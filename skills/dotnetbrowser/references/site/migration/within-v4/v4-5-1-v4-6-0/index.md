
# Migrating from 4.5.1 to 4.6.0

## Removed permission type

Chromium 159 removed the top-level storage access permission type. As a result,
`PermissionType.TopLevelStorageAccess` was removed in DotNetBrowser 4.6.0.

Remove references to this enum member from your application, including any
comparisons or branches in permission handlers. There is no replacement
permission type for this member. The numeric values of the remaining
`PermissionType` members have not changed.
