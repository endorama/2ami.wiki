![logo](https://user-images.githubusercontent.com/526307/181801143-51cf206e-baba-4071-a8fb-37a4ab2ec5de.svg)


Welcome to the `2ami` wiki!

These pages aim to help you in understanding and using `2ami`.

`2ami` is a two factor authentication password generator for the CLI that stores [[2FA secrets|How does 2FA works under the hood?]] in the [[Operating System secure storage]], avoiding storing them in cleartext. [[Why is this approach better?|Benefits of using OS secure storage]].

OTP Secret keys are saved and retrieved from system keyring at each use, so are not being kept in process active memory if not during operation explicitly requiring them.

**Security considerations:** the secrets are still being loaded in memory when adding a new key and generating a new token, even if for a small amount of time.
I believe this is a safe enough approach (in a normal threat model, please consider yours), and is surely better than plain secrets on file system. 
Happy to discuss security improvements! :)

**Note:** This software has **not** been security reviewed by a third party.

## Keyring/Keychain encryption

Enabled secret storage backends are:
* [macOS Keychain](https://support.apple.com/en-au/guide/keychain-access/welcome/mac)
* [Windows Credential Manager](https://support.microsoft.com/en-au/help/4026814/windows-accessing-credential-manager)
* Secret Service ([Gnome Keyring](https://wiki.gnome.org/Projects/GnomeKeyring), [KWallet](https://kde.org/applications/system/org.kde.kwalletmanager5))

More storage are available, a full list can be found [here](https://github.com/99designs/keyring). If you are interested and able to test with the specified backend, just open a issue to have it added.

## Installation

Go to the [Release tab](https://github.com/endorama/2ami/releases) and grab your executable. Download it and add execution permissions.

You can watch for new releases through GitHub by watching the repository!

## Generated tokens

Generated token are formatted as Google Authenticator: zeros are prepended in
place of missing digits.

Custom formatters may be implemented if needed.

## Known issues

None.
