# Changelog

**Unreleased**
- Registration refuses an RSA key under 2048 bits, or with an even exponent or one below 3
  (from cbpasskeys 0.3.0). RSA passkeys already on file keep signing in.
- When the sign-in options named no user, `verify()` refuses an answer without a `userHandle`
  (WebAuthn 7.2, step 6; from cbpasskeys 0.3.0). Usernameless sign-in only offers discoverable
  passkeys, which always send one, and sign-ins for a named user still don't need it.

**0.3.1**
- A sign-in without `userHandle` (a non-discoverable passkey) failed with
  "The requested key [userHandle] was not located" in apps that load
  bx-compat-cfml. Fixed.
- The specs run twice, plain and with bx-compat-cfml loaded.

**0.3.0**
- Browser answers are now verified by webauthn4j 0.32 (shipped in `libs/` with
  Jackson 3) instead of the module's own CBOR, COSE and signature code, which is
  gone. Attestation statements of every format are checked for consistency.
- **Breaking:** registration needs `attestationObject`. Every browser sends it,
  and `client/passkeys.js` always did; answers with only `authenticatorData` and
  the SPKI `publicKey` are refused.
- `register()` and `verify()` report `backupEligible` and `backedUp`.
- Answers from a cross-origin frame are refused at registration too, and
  an answer that says it's backed up but not backup eligible is refused.
- `userVerification`, `residentKey` and `origins` settings are validated when the
  RelyingParty is built.
- The specs run in a BoxLang home of their own (`bash scripts/test.sh`), so an
  installed copy of the module can't stand in for the checkout.
- The credential table and the `CredentialStore` interface are unchanged;
  passkeys registered with 0.2 keep working.

**0.2.0**
- **Breaking:** with `origins` empty, only `https://<rpId>` is allowed now, not
  its subdomains. Set the new `allowSubdomains: true` (or list `origins`) to
  allow them.
- **Breaking:** `CredentialStore.updateUsage()` returns a boolean and must save
  only while the counter moves forward (or stays 0), in one step. Custom stores
  need updating.
- A cloned key that sent counter 0 got past the clone check and reset the
  stored counter to 0. Any counter that doesn't move forward is now refused.
- Two sign-ins racing with the same counter can't both succeed:
  `TableCredentialStore` updates with `sign_count < ?`, and the memory store
  checks under its lock.
- Taking a challenge is locked per session, so one assertion can't be used by
  two parallel requests.
- Registration and sign-in keep separate challenges, so starting a sign-in (in
  another tab, say) no longer cancels a registration in progress.
- Registration requires the COSE key in `authenticatorData`; a browser SPKI key
  is checked against it rather than trusted on its own.
- Credential ids over 1023 bytes are refused, ids are stored in canonical
  base64url, and transports are capped at 10 distinct entries.
- `maxPerUser` is checked at registration too.
- Sign-in refuses passkeys whose algorithm was taken out of `algorithms`.
- SQL scripts: binary collations on `credential_id` and `user_id` (MSSQL,
  MySQL); `name` is bound as `nvarchar` so non-ASCII names survive on MSSQL.
- `MemoryCredentialStore` matches user ids exactly and reads under its lock.
- Module defaults live only in `RelyingParty`; one `SecureRandom` and Base64
  coder are shared.

**0.1.0**
- First release, extracted from DismalThreads.
- WebAuthn registration and sign-in with attestation `"none"`, using only
  JDK crypto (`java.security`).
- ES256 (P-256), Ed25519 and RS256 keys, read from the browser's SPKI
  `getPublicKey()` or the COSE key in `attestationObject` (built-in CBOR
  decoder).
- Single-use, expiring challenges kept in a session struct you pass in.
- Pluggable credential stores: `TableCredentialStore` and
  `MemoryCredentialStore` ship with the module.
- `passkeyRelyingParty()` BIF and a browser client helper.
