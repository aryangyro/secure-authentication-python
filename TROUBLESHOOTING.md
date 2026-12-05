# Troubleshooting — when the login system misbehaves

This is the "something is wrong, what do I check first?" companion to
the README. Each problem below is a common one in authentication code,
with the first checks that actually help — and the mistake people
usually make instead.

## 1. "Nobody can log in after I changed something"

**Symptoms:** logins that worked yesterday now fail for every user,
or for every user on one path (web, API, mobile).

**Check first:**
- Did a secret change? A new JWT signing key, a rotated bcrypt
  setting, or a changed OTP secret invalidates everything that was
  issued under the old one. Check what changed, not who is logging in.
- Is the clock right? Tokens and one-time codes are time-sensitive. A
  server clock that drifted by a few minutes makes every OTP "wrong"
  and every token "expired".
- Is it every user, or every *new* user? If old users work and new
  ones do not, the registration path broke, not the login path.

**Common mistake:** resetting everyone's password. That does not fix
a rotated signing key or a skewed clock, and it locks out users who
were fine a minute ago.

## 2. "The OTP never works"

**Symptoms:** users type the code they received and it is rejected
every time, or rejected most of the time.

**Check first:**
- Is the code being checked against the right user? A store keyed by
  the wrong field (email instead of username, or a session id that
  changed) will never match.
- Has the code already been used, or expired? A code that allows
  unlimited retries, or one that never expires, is a security bug —
  but a code that expires in 30 seconds is a usability bug. Check
  the window the code actually allows.
- Is the code being compared with `==`? In Python, a timing-safe
  comparison (`hmac.compare_digest`) is the right tool, and a plain
  `==` on a secret is a mistake the COMMON_MISTAKES.md file already
  covers — but a comparison that fails because one side is a string
  and the other is an integer will reject every correct code.

**Common mistake:** making the code longer or the window shorter.
That does not fix a comparison bug or a store keyed by the wrong field.

## 3. "The token works even after I revoked it"

**Symptoms:** a token that was revoked, or a user whose password was
changed, can still access protected resources.

**Check first:**
- Is the revocation actually checked at the point of use? A token
  that is validated only by its signature will keep working until it
  expires, no matter what the revocation list says — unless the code
  looks at the list.
- Is there a cache in the way? A cached "valid" result can outlive
  the revocation that should have ended it.
- Did the password change revoke the tokens at all? Changing a
  password should end existing sessions, but only if the code does
  that on purpose. Nothing about a password change revokes tokens
  automatically.

**Common mistake:** assuming expiry will handle it. A token that is
valid for a week is a week-long hole after a compromise.

## 4. "Accounts keep getting locked out"

**Symptoms:** real users are locked out after a handful of failed
attempts, and the helpdesk is flooded.

**Check first:**
- Is something hammering the login? A misconfigured service, a
  script with an old password, or an attacker trying passwords will
  trip a lockout counter that was meant for humans.
- Is the lockout per account, or per IP? A per-IP lockout punishes
  everyone behind one office NAT when a single account is attacked.
- Is the counter reset on a successful login? A counter that only
  ever goes up locks out a user who mistyped twice on Monday and
  three times on Friday.

**Common mistake:** removing the lockout entirely. The fix is a
smarter lockout — a delay that grows, a captcha, or a per-account
limit — not no limit at all.

## 5. "The tests pass but the login is still broken"

**Symptoms:** `test_auth.py` is green, but real logins fail in a way
the tests never catch.

**Check first:**
- Do the tests use the same code path as the real login? A test that
  calls the password check directly never exercises the OTP step, the
  token step, or the file handling in between.
- Are the tests running against real files or fakes? A test that uses
  a fresh temporary `users.json` never sees the corrupted or
  half-written file that a real run produces.
- Is the failure in the part nobody tested — the demo mode, the
  interactive prompt, the fallback when bcrypt is not installed?
  The untested path is where the bug lives.

**Common mistake:** adding a test for the exact bug and stopping there.
Write the test, then ask what neighbouring path has the same shape
of problem.

## A short checklist to keep

- [ ] After any secret or key change, check what it invalidates.
- [ ] Server clocks are synced — OTPs and tokens depend on it.
- [ ] Revocation is checked where the token is used, not just where
      it is issued.
- [ ] Lockouts are per account, reset on success, and grow slowly.
- [ ] Tests exercise the whole login path, not just one function.
