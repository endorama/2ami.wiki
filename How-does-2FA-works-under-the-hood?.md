Two factor authenticator, popular under the acronym of 2FA, is an implementation of [multi-factor authentication](https://en.wikipedia.org/wiki/Multi-factor_authentication) where two different factors have to be presented to the authentication system to be granted access.

From Wikipedia:
> A good example of two-factor authentication is the withdrawing of money from an [ATM](https://en.wikipedia.org/wiki/Automated_teller_machine); only the correct combination of a [bank card](https://en.wikipedia.org/wiki/Bank_card) (something the user possesses) and a [PIN](https://en.wikipedia.org/wiki/Personal_identification_number) (something the user knows) allows the transaction to be carried out. Two other examples are to supplement a user-controlled password with a [one-time password](https://en.wikipedia.org/wiki/One-time_password) (OTP) or code generated or received by an [authenticator](https://en.wikipedia.org/wiki/Authenticator) (e.g. a security token or smartphone) that only the user possesses.[[4]](https://en.wikipedia.org/wiki/Multi-factor_authentication#cite_note-4)

On the web, 2FA is associated with a password (something you know) and a **one time password** (also called OTP or **2FA token**)(something you have). 

## But how does it work?

Before being able to use two factor authentication, you need a setup step, where usually the service you are trying to setup shows a QR Code, that represent a textual secret, that needs to be added to an authenticator application. 

This secret is **shared** between the authentication system **and** the authenticator app: both of them (given the same configuration) can generate the same one time passwords, thus the authentication system is able to verify that a given one time password has been generated from a given secret, confirming the _identity_ of who inserted it.

Once the setup is complete, there will be no other exchange of information that could lead to any third party being able to generate the same one time passwords. The shared secret is uniquely associated to a user and is randomly generated.

## TOTP and HOTP

There are 2 main algorithms for one time passwords:
- [HOTP](https://en.wikipedia.org/wiki/HMAC-based_one-time_password): HMAC-based; uses a secret and a counter;
- [TOTP](https://en.wikipedia.org/wiki/Time-based_one-time_password): time-based extension of HOTP; uses the current time in place of the counter used in HOTP;

The most common algorithm is TOTP, used to generate a 6 digit sequence every 30 seconds.

## One time passwords?

The password generated from the secrets rotate very fast.

## Why should I protect it?

If an attacker can get the secret, they will be able to generate infinite one time passwords as if they where the legitimate user. 

## What happens if the secret is leaked?

The reason why is called **two** factor authentication is that it prevents the attack scenario in which an attacker knows **a single piece** of information and can leverage that to authenticate as the user.

Having both password and secret creates 4 cases to examine:
1. password not leaked, 2FA secret not leaked: 🛡 that's where we want to be!
2. password leaked, 2FA secret not: 🛡 the attacker is not able to login
3. password not leaked, 2FA secret leaked: 🛡 the attacker is not able to login
4. password leaked, 2FA secret leaked: 🧟 the attacker is able to login

Which is great! The only way an attacker is able to login is by retrieving 2 different piece of information, compare to 1 when we don't use 2FA.

