# Frequently asked questions

Questions people usually ask after reading the `README.md` and running
the demo. If your question is not here, re-read the "Threats this
project is designed against" section of the README — the answer is
often in there.

---

## Why does the OTP have to be 6 digits?

Six digits is the common standard (it is what most authenticator apps
use), and it is a balance: long enough that guessing is impractical
inside the short time window, short enough that a person can type it
without mistakes. A 4-digit code would be guessable; a 10-digit code
would annoy everyone. The exact number matters less than the rules
around it — one use only, expires fast, limited attempts — and those
are all in the code.

## Why do tokens expire? Can I just make them last forever?

You could, but then a stolen token works forever, which defeats the
point of having a login at all. Expiry limits the damage: even if
someone copies a token, it stops working soon. Real systems use two
tokens for this reason — a short-lived access token and a longer-lived
refresh token that can be revoked. This project keeps it simple with
one token and an expiry, so you can see the idea clearly.

## What happens if I delete `otp_store.txt`?

Nothing breaks permanently. The file is just where OTPs are stored
while they are waiting to be used. If you delete it, any OTP that was
waiting is gone, so that login attempt cannot finish — you just log in
again and a new code is generated. The same is true of `tokens.txt`:
deleting it logs everyone out, because the stored tokens are gone.

## Can I use this project for a real website?

Not as it is. It is a learning project, and the README's "Limitations"
section explains why: passwords are stored in a plain file, OTPs are
stored in a plain file, and there is no HTTPS, no database, and no
protection against someone reading the files directly. The ideas are
real — hash passwords, use a second factor, expire tokens — but a real
system needs all of those ideas implemented with proper infrastructure
around them. Treat this as a map, not a finished building.

## Why does the account lock after 5 wrong tries, and not 3 or 10?

Five is a compromise. Three is safer but locks out real users who just
typo their password twice. Ten gives an attacker more guesses. There
is no magic number — what matters is that there *is* a limit, that
failed attempts are logged, and that the lockout actually stops further
tries instead of just showing a warning. If you change the number in
the code, change the tests to match.

## Why is the password hashed with bcrypt and not just SHA-256?

SHA-256 is fast, and fast is bad for passwords: an attacker can try
billions of guesses per second. bcrypt is deliberately slow, and it
also handles the salt for you. The README explains this in "Part 1:
passwords and hashing", and `EXERCISES.md` has an exercise where you
compare bcrypt with PBKDF2 yourself. The short version: use a
password-hashing function for passwords, and a fast hash like SHA-256
for things like file integrity, where speed is what you want.

## I typed the right OTP and it still failed. Why?

Check these in order:

1. **Did it expire?** OTPs in this project live for a short time. If
   you waited too long, generate a new one.
2. **Did you already use it?** Each code works once. Using it a second
   time fails on purpose.
3. **Did you type it exactly?** A 6-digit code with a typo is just a
   wrong code — there is no "close enough".
4. **Did the account get locked?** Too many wrong passwords before the
   OTP step locks the account, and the OTP will not save it.

## What is the difference between revoking a token and letting it expire?

Expiry is automatic — the token stops working when its time runs out,
whether anyone asked it to or not. Revocation is manual — you decide
*now* that a token should stop working, for example because the user
logged out, changed their password, or reported their device stolen.
A good system needs both: expiry for the normal case, revocation for
the urgent one.
