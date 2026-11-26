# Self-Check: Secure Authentication in Python

Five questions to test whether the ideas in this project actually stuck. Answer from memory first, then check the answer underneath.

## Question 1

A user types the right password, gets an OTP, and types it in correctly — but the OTP was generated 90 seconds ago. Does the login succeed? Why?

<details>
<summary>Answer</summary>

No. The OTP **expires after 60 seconds**. When it is checked, the program compares the current time with the stored expiry time, and an expired OTP is deleted from `otp_store.txt` and logged as `otp-expired`. If someone intercepts an OTP, they have a minute at most. The demo shows the opposite case working — a fresh OTP used within its lifetime — but the expiry is what makes a stolen code useless a minute later.
</details>

## Question 2

Bob's OTP is `123456`. He types `123456` and gets in. Then he types `123456` again. What happens — and why is that the right behaviour?

<details>
<summary>Answer</summary>

The second attempt **fails**: "no OTP found for this user." A correct OTP is **deleted immediately after it passes** — single use, by design. Reusing a stolen code is impossible, because there is no code left to reuse. This is also why the demo tries the same OTP again after the first success: to prove reuse fails.
</details>

## Question 3

Alice types 5 wrong passwords and her account locks. Then she types the correct password. What happens — and what is the trade-off in locking an account this way?

<details>
<summary>Answer</summary>

She is still refused: **locking works even for the right password** — that is the point. An attacker cannot keep guessing forever. The trade-off is that an attacker who knows a username can lock that person out on purpose. Real systems handle that with unlock steps (email reset, waiting time, admin unlock). This project keeps the simple version — lock after 5 — so the idea is easy to see, and the README says so honestly.
</details>

## Question 4

An attacker copies bob's token from `tokens.txt` and tries to change the payload so `user` becomes `alice`. Why does the protected resource still refuse them?

<details>
<summary>Answer</summary>

Because the token is **signed**. A JWT has three parts — header, payload, signature — and the signature is made with a secret key using HMAC-SHA256. Anyone can read the payload, but changing `user` to `alice` breaks the signature, because the signature no longer matches the payload. `validate_token()` checks the signature before anything else, so a forged token is rejected. That only holds while the secret stays secret — which is why the demo key in the code must never be used for real.
</details>

## Question 5

Bob logs in, gets a token, and uses the protected resource. Then an admin revokes his token. Bob tries the resource again with the same token, 5 minutes later — well inside its 15-minute life. What happens, and why do tokens need revocation as well as expiry?

<details>
<summary>Answer</summary>

Access is **denied**. `revoke_token()` changes the token's status in `tokens.txt` from `active` to `revoked`, and `validate_token()` checks status before anything else. Expiry alone is not enough: a stolen token would stay valid for up to 15 minutes, and 15 minutes is plenty of time to do damage. Revocation is how you log someone out, or kill a token you suspect is stolen, right now instead of waiting for it to expire.
</details>

## Spot the mistake

A teammate says: "Our login is safe — we use JWTs, and JWTs are encrypted." What is wrong with that?

<details>
<summary>Answer</summary>

Two things. First, a JWT is **signed, not encrypted** — anyone can read the payload; the signature only proves it has not been changed. Second, using JWTs does not make a login safe by itself. The token must actually be **validated**: signature checked, expiry checked, status checked. The README's common-mistakes section says it plainly — accepting a JWT without checking its expiry or signature means an expired or forged token gets straight through.
</details>

## Scoring yourself

- **5–6 right:** You understand the full flow — password, OTP, token — and the reason behind each rule. Try breaking it on purpose: edit `auth_app.py` to skip the expiry check and watch the tests catch it.
- **3–4 right:** Solid. Re-read the part you missed — the OTP rules and the token checks are the two places where the security actually lives.
- **0–2 right:** Run the demo (`python3 auth_app.py`) and follow it step by step, then run the tests (`python3 test_auth.py`). Watching alice lock and bob get in makes the layers click faster than reading about them.
