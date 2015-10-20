**Storage of sensitive data** is the core business of Clipperz.

Every piece of information that the user inserts in the application is encrypted in the browser, and then **sent** to the server, which has no idea of the content.

When the client needs the data back, it will dispatch a request to the server, **receive** the encrypted data, do the decryption, and integrate the clear text in the UI.

# Index card
The first contact between the client and the server's data happens upon successful login. Here the server doesn't send the whole amount of data, but rather a summary of it without detailed information. We call this summary the **index card**, and its content notably includes:
* The list of cards
* The list of direct logins
* The list of attachments

This is the information that is needed to render the application interface before the user takes any action.

## Data Structures
The `User` object is responsible for keeping the index card information.

This is done through a number of headers modelling the whole information. This headers are:
* `User.Header.RecordIndex`
* `User.Header.Preferences`
* `User.Header.OneTimePasswords`

Notably, the RecordIndex contains the list of `Record` objects. These objects are instantiated providing the information from the index card (not much more than their title); they will be responsible of requesting more data to the server when needed (eg. when displaying a card's details).

## Creating the Index Card
When an index card is **not available** (that is, when a new user has just registered), empty values are created with `User.initialSetupWithNoData()`.

## Fetching the Index Card
When the user logs in, the encrypted index card needs to be downloaded, decrypted, and stored in `User`. The `MainController` instantiates an empty user at **login** time, and then fills it with the index card information.

This is done through a chain of calls that starts in `MainController.runApplication()` (called by `MainController.doLogin()`), and eventually reaches the method `MainController.getRecordsInfo()`. This method will call its counterpart `User.getRecordsInfo()`, which will try to access `User.Header.RecordIndex`, that is supposed to contain the index card information:

    MochiKit.Base.method(this, 'getHeaderIndex', 'recordsIndex'),

In order to do this, `User.getHeaderIndex()` will call `User.getServerData()`, which normally would simply return the `User._serverData` cached variable, which is where the headers are stored.

As this variable in this case is not set (the `User` object was just created), `getServerData()` will send a `getUserDetails` message to the server:

    innerDeferredResult.addMethod(this.connection(), 'message', 'getUserDetails');

The server will then answer with the encrypted index card. The returned server data is then given to `User.unpackServerData()`, which instantiates all the `User.Header.*` objects and stores them into the the `User._serverData` field.

The index card is now loaded.

## Updating the Index Card
Whenever the information in the headers changes (eg. when a new record is added, the user preferences are updated, etc.) the updated index card must be packed, encrypted and sent to the server.

This is done in `User.saveChanges()`, which calls `User.prepareRemoteDataWithKey()` to prepare the data, and issues the `saveChanges` message to the server:

    deferredResult.addMethod(this.connection(), 'message', 'saveChanges');

# Pending Changes
[...]

# Transient state
As of today, it is not 100% clear what is the role of the transient state. Its most likely use is to keep extra information about Direct Logins (and, later, Attachments) that would be lost with the standard rollback procedure.

# Record details
When the User clicks on a card, an additional request is made to the server to download the encrypted card details.

# Saving Changes
Pending changes to the user data have to be **encrypted and sent** to the server to be integrated permanently. This is done through the `User.saveChanges()` method. This method is responsible of aggregating all the current header data into a new index card, and send it to the server with a `saveChanges` message.