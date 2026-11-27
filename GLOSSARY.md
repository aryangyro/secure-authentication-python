# Glossary — Secure Authentication in Python

The README already has a short glossary of the terms used most in this
project. This file adds the terms you will meet when you read further
about logins, tokens and multi-factor authentication. Plain English,
one or two lines per term, in alphabetical order.

## The terms

- **Access token** — a short-lived token that proves a login happened
  and lets its holder use a service. The JWT in this project is an
  access token. It should expire quickly, so a stolen one does not
  work for long.
- **Account recovery** — the process for getting back into an account
  when the normal login stops working: a forgotten password, a lost
  phone, a locked account. It has to be secure, or it becomes the
  easiest way in for an attacker — most account takeovers happen
  through weak recovery, not through breaking the login itself.
- **Authenticator app** — an app on your phone that generates one-time
  codes, such as Google Authenticator or Microsoft Authenticator. It is
  the usual way TOTP is delivered in real systems, instead of a code
  stored in a file like this project does for demonstration.
- **Claims** — the pieces of information inside a token's payload: who
  the user is, when the token expires, what it is allowed to do. The
  payload in this project has two claims, `user` and `exp`. Anyone can
  read claims; the signature is what proves they are genuine.
- **Credential stuffing** — taking username and password pairs leaked
  from one site and trying them on many other sites, betting that
  people reuse passwords. Lockout and rate limiting are the defences
  that slow it down.
- **FIDO2 / passkey** — a login method where the device itself proves
  who you are, usually with a fingerprint or face scan, using public-key
  cryptography. The password never leaves the device and cannot be
  phished, which is why passkeys are called phishing-resistant. This
  project uses passwords plus OTP; passkeys are the next step up.
- **HOTP — HMAC-based One-Time Password** — a one-time code based on a
  counter: each code is generated from a secret and a number that goes
  up by one each time. TOTP is the same idea, but based on the time
  instead of a counter.
- **Password spraying** — the opposite of brute force: instead of trying
  many passwords against one account, the attacker tries one common
  password against many accounts. It avoids lockout, because no single
  account gets many failed attempts. Rate limiting by IP address and
  watching for many accounts failing at once are the usual defences.
- **Phishing-resistant MFA** — a second factor that cannot be tricked by
  a fake login page. An OTP typed into a fake page can be stolen and
  used at once; a passkey cannot, because it only works for the real
  site. That is the difference that matters most in practice.
- **Rate limiting** — capping how many attempts someone can make in a
  short time: for example, five login attempts per minute from one IP
  address. It is the defence this project does not have — lockout
  protects one account, rate limiting protects the whole system.
- **Refresh token** — a long-lived token whose only job is to get a new
  access token when the old one expires, so the user does not have to
  log in again. It must be stored safely and revocable, because a
  stolen refresh token is almost as good as a password.
- **Secret rotation** — replacing a signing secret on a schedule, or
  after a suspected leak, so tokens signed with the old secret stop
  working. The demo secret in this project is fixed; a real system
  rotates it.
- **Session fixation** — an attack where the attacker sets a victim's
  session identifier before they log in, then uses the same identifier
  afterwards. The fix is simple: give the user a fresh session
  identifier the moment they log in.
- **Session hijacking** — stealing a logged-in user's token or session
  identifier and using it as if you were them. Short token lifetimes,
  HTTPS everywhere, and checking the token on every request all make
  it harder.
- **Signature** — the part of a token that proves it is genuine. It is
  made by signing the header and payload with a secret key. Change
  anything in the token and the signature no longer matches, which is
  how forgery is detected.
- **SSO — Single Sign-On** — logging in once and getting access to many
  services without logging in again for each one. Convenient, and it
  means one strong login protects everything — but it also means one
  compromised login exposes everything.
- **TOTP — Time-based One-Time Password** — a one-time code that changes
  every 30 seconds, generated from a shared secret and the current
  time. It is the standard behind authenticator apps. This project's
  OTP is a simpler version: a random 6-digit code with a 60-second
  expiry and a 3-attempt limit.

## Terms that are easy to mix up

- **Authentication vs authorisation** — authentication is proving who
  you are; authorisation is what you are allowed to do once that is
  settled. This project does authentication. Checking whether bob may
  see the admin page would be authorisation.
- **Access token vs refresh token** — the access token is short-lived
  and does the work; the refresh token is long-lived and only gets new
  access tokens. Losing an access token is a 15-minute problem. Losing
  a refresh token is a much bigger one.
- **OTP vs TOTP** — OTP is the general idea, a code that works once.
  TOTP is one specific way of making it, from a secret and the time.
  This project uses a random OTP; authenticator apps use TOTP.
