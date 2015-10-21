Messages are the way the client JS application makes **API calls** to the backend.

| Message | Parameters | What does it do | Who calls it |
|---------|------------|-----------------|--------------|
| `getUserDetails` | _none_ | Retrieves the Index Card | `User.getServerData()`
| `saveChanges` | `{user: <DATA>, records: <DATA>}` | Sends encrypted user data to the server | `User.saveChanges()`
| ... |