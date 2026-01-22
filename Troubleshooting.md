# Troubleshooting & Tips

## SQL To "Bump all contacts"

If CardDav seems stuck, you can bump all contacts to make them appear in the [ListContactsChangedSince](https://github.com/steveredden/KindredCard/blob/91ae2f5c20b8794d235b095871834a3338f7288e/internal/db/contacts.go#L752) function.

This hardcodes `user.id` == `1` in three places -> update as needed

```sql
UPDATE users SET addressbook_sync_token = addressbook_sync_token + 1 WHERE id = 1;
UPDATE contacts SET version_token = (SELECT addressbook_sync_token FROM users WHERE id = 1), last_modified_token = EXTRACT(EPOCH FROM now())::int, etag = md5(random()::text) WHERE user_id = 1 AND deleted_at IS NULL;
```
