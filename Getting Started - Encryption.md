# Client-side encryption

A user-specified key ID is required to allow identification of which key was used to encrypt an object. Performing encryption within the client grants users of java-manta the ability to prevent access to application data in situations where manta itself might be compromised. At the same time, this means that there is no server-side assistance for performing encryption and it is entirely up to the user of java-manta to manage their encryption secrets.

## Enabling encryption

In order to enable client side encryption for downloading and decrypting encrypted files, please set the following parameters.

- `manta.client_encryption`/`MANTA_CLIENT_ENCRYPTION` - set to `true`
- `manta.encryption_key_id` to a meaningful identifier for the actual key being used
- `manta.encryption_algorithm` the Java Cipher name of the algorithm to use when encrypting. See the table below for potential values and their respective features.
- The key itself, specified through one of the following parameters:
  - `manta.encryption_key_bytes` - raw `byte[]` representation of the key. Can only be specified through a setter, the system property name is used only for reference.
  - `manta.encryption_key_bytes_base64`/`MANTA_ENCRYPTION_KEY_BYTES` - a base64 representation of the secret key

Below is a table of each of the supported encryption algorithms and the features they provide. Additional information
about how these encryption modes differ is available [here](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation)
and [here](https://security.stackexchange.com/questions/52665/which-is-the-best-cipher-mode-and-padding-mode-for-aes-encryption).

| Algorithm                            | Range Requests                     | Authenticated Encryption       |
|--------------------------------------|------------------------------------|--------------------------------|
| AES128/GCM/NoPadding                 | No                                 | Yes                            |
| AES192/GCM/NoPadding                 | No                                 | Yes                            |
| AES256/GCM/NoPadding                 | No                                 | Yes                            |
|                                      |                                    |                                |
| AES128/CTR/NoPadding                 | Yes                                | No                             |
| AES192/CTR/NoPadding                 | Yes                                | No                             |
| AES256/CTR/NoPadding                 | Yes                                | No                             |
|                                      |                                    |                                |
| AES128/CBC/PKCS5Padding              | No                                 | No                             |
| AES192/CBC/PKCS5Padding              | No                                 | No                             |
| AES256/CBC/PKCS5Padding              | No                                 | No                             |

All algorithms will honor the `manta.encryption_auth_mode` setting. This setting can be used to ensure that _all files_ downloaded using a client with encryption enabled will be authenticated by the client. Algorithms which do not support authenticated encryption will include an [HMAC](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) at the end of the object payload. The calculated HMAC is used to verify that the bytes which were downloaded match the bytes the user intended to send.

## Changing encryption settings

In order to simplify certain operations within the client, toggling encryption and changing the algorithm after client instatiation is not supported. Modifying encryption settings requires creating a new client. Don't forget to close the previous client to avoid resource leaks.
