Messages are the way the client JS application makes **API calls** to the backend.

# Summary
| Message | Parameters | What does it do | Called by |
|---------|------------|-----------------|--------------|
| `getUserDetails` | _none_ | Retrieves the Index Card | `User.getServerData()` |
| `getRecordDetail` | `reference`_(str)_ | Retrieves encrypted record data | `User.getRecordDetail()` |
| `saveChanges` | `user`_(obj)_<br> `records`_(obj)_ | Sends encrypted user data to the server | `User.saveChanges()` |
| ... |
| `uploadAttachment` | `attachmentReference`_(str)_<br> `recordReference`_(str)_<br> `arrayBufferData`_(str)_ | Sends attachment data | `MainController.uploadMessageCallback()` |
| `downloadAttachment` |  `reference`_(str)_ | Retrieves attachment encrypted data | `MainController.downloadMessageCallback()` |

# Sample messages
## getRecordDetail
**Request**

```js
{
    reference: 'b56413ce2384696e76261660790d452997ff59f3d9feaa90b1dc3ad121d3558d'
}
```

**Response**

```js
{
    attachmentStatus: {
        c01d4514b96d9b7cc3f08348a40581a70f7c6a7ba4df8ec8397162386c18abd8: 'AVAILABLE'
    }

    [...]
}
```

**Note**

To the server knowledge, an attachment could be **available** (its `uploadAttachment` request was completed), **processing** (an `uploadAttachment` request is in progress), or not existing at all.

The only information that is currently used by the client is whether the attachment is available or not. When an attachment is processing, status information comes from the `uploadAttachment` request itself. However, another instance of the client wouldn't have visibility on `uploadAttachment` requests spawned somewhere else: in this case server information is necessary to tell between broken attachments and attachments that are being uploaded. 

## saveChanges (added or removed attachments)
**Request**

```js
{
    user: [...]
    records: {
        deleted: [...],
        updated: [
            {
                record: {
                    data: 'ieLN7GqqzlCfBeJoFguGvvhFOtQ+MLORugC0t+U4KxzJ514UxE...',
                    reference: 'b56413ce2384696e76261660790d452997ff59f3d9feaa90b1dc3ad121d3558d',
                    version: '0.4'
                },
                attachments: [
                    'c01d4514b96d9b7cc3f08348a40581a70f7c6a7ba4df8ec8397162386c18abd8',
                    '30279818fd72c3e908d0ba8c945db1f72a39a8a35b826856be2bd7bc6260cc54'
                ]
            }
        ]
    }
}
```

**Response**

```js
{
   lock: '4bb56b202fd4394371efab20da1328ec25b6d2904f3e70839234b7acdf6675c6',
   result: 'done'
}
```

**Notes**

Along with every modified record, a list of attachment references is sent. This is the list of all the attachments that are now stored inside the record data.

Each of these attachments may already be stored in the server, but it is also possible that an `uploadAttachment` request is in progress, and therefore the server doesn't have any data yet.

It is also possible that the server has more attachments associated to the record than the ones sent with `saveChanges`. This means that the user has deleted some of the card's attachments: all the attachment data that appears in the server, but doesn't appear in saveChanges should now be removed.

## uploadAttachment
**Request**

FormData:

* method: `message`
* version: [...]
* parameters: `{..., parameters: {..., parameters: {..., parameters: <PARAMETERS>}}}`
* arrayBufferData: _(ArrayBuffer)_

\<PARAMETERS\>:

```js
    {
        attachmentReference: 'c01d4514b96d9b7cc3f08348a40581a70f7c6a7ba4df8ec8397162386c18abd8',
        recordReference: 'b56413ce2384696e76261660790d452997ff59f3d9feaa90b1dc3ad121d3558d',
        version: '1.0'
    }
```

**Response**

    {}

**Notes**

This message is responsible for storing the attachment content in the backend. It should also keep track of the attachment→record relation, that will be needed to compute the `attachmentStatus` result field in `getRedordDetail`.

As the attachment binary data can in principle be very big, the payload cannot be sent as a serialized JSON object as it happens with all the other methods. Instead, a Blob object is built from the input Array, and sent with a **FormData** structure. Because of this, the server must be able to receave a `multipart/form-data` request.


## downloadAttachment

**Request**

    {
        reference: 'b56413ce2384696e76261660790d452997ff59f3d9feaa90b1dc3ad121d3558d',
    }

**Response**

    (ArrayBuffer)

**Notes**

As it is for the parameters in `uploadAttachment`, here the result cannot be a JSON serialized string. Instead, binary data are sent from the server, and read as an **ArrayBuffer** by the proxy.

This structure prevents toll information to be piggybacked with the answer: the next request will need to explicitly send a `knock` signal to the server (this happens sutomatically).