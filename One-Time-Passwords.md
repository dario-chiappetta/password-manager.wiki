A One Time Password (OTP) is a string that can be used to log into Clipperz in place of the normal Passphrase. After the first time an OTP is used (successfully or not), it is disposed, so that it cannot be used a second time.

This is how an OTP looks like:
`ytqj x35t - 05ec mnr7 - gg7v k7x5 - zdy1 tkvn`

# Storage
Information about the OTP is distributed in different places of the application:
* The **User Header** contains information that will be sent encrypted to the server. The `oneTimePasswords` section of the header stores a list of OTPs; more precisely it contains an Object, where every key is an OTP reference, and every value is an Object containing
    * The value of the OTP itself
    * The label of the OTP
* The **server** stores some more (unencrypted) information about the OTP, indexed by reference, namely
    * Status (`ACTIVE`, `REQUESTED`, `USED`, `DISABLED`)
    * Creation date
    * Usage date
    * Key (Double SHA-256 hash of the OTP value)
    * Key Checksum (Double SHA-256 hash of Username+OTP), used to verify that an OTP is used with its legit username
    * The Passphrase of the user, encrypted using the OTP as the key

# Messages
This is a list of the Connection Messages involved in OTP handling:
* `getOneTimePasswordsDetails` - Returns an object where every key is the reference of a user's OTP, and every value is an Object containing
    * `status`
    * `requestDate`
    * `connection` - Connection information, only for already requested OTPs
        * `ip`
        * `browser`
* ...

# Note
* Everytime the user changes his passphrase, the OTP server data (that is, the passphrase itself encrypted using the OTP as key) must be updated accordingly.
* When the dev backend cannot find a passphrase, it will still return some random data. Therefore this kind of error shows up in the debugger as a _corrupted message_ error.