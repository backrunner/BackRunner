OpenPGP key rotation — 2026-12-03

Old primary fingerprint: 603C66EF997A579DE2E3014CE06B8067F7F8FD31
Old signing subkey:     6CE4B89025EF65A38EE6A28A586FB032492AEE7C
New primary fingerprint: 523423516EC1DB4BBE24D495E28C49FC1E5F08DE
Old primary key expiration: 2026-12-10 23:59:00 Asia/Singapore (2026-12-10 15:59:00 UTC).
New algorithm: RSA-4096 (not post-quantum cryptography).

old-signs-new.asc: the old key signs the claim containing the NEW primary fingerprint.
new-signs-old.asc: the new key signs the claim containing the OLD primary fingerprint.
mutual-claims.txt: both original clear-signed blocks, concatenated for copying into a message.
The claim wording is preserved exactly as requested, including "is hold by me."

Import the public certificates and verify the TWO claims separately:

    gpg --import old-public-key.asc new-public-key.asc
    gpg --no-auto-key-retrieve --status-fd 1 --verify old-signs-new.asc
    gpg --no-auto-key-retrieve --status-fd 1 --verify new-signs-old.asc

Expected VALIDSIG signing fingerprint for old-signs-new.asc:
    6CE4B89025EF65A38EE6A28A586FB032492AEE7C
Expected corresponding primary fingerprint:
    603C66EF997A579DE2E3014CE06B8067F7F8FD31
Expected VALIDSIG signing/primary fingerprint for new-signs-old.asc:
    523423516EC1DB4BBE24D495E28C49FC1E5F08DE

Compare the old primary fingerprint with your existing trusted record before
migrating trust. Signature validity alone does not authenticate the initial identity.
Verify each .asc file separately; a single invocation over mutual-claims.txt
is not a substitute for checking both statements.

Both claims were verified using only the exported public certificates in an
isolated verification environment. The extracted plaintext, full signer and
primary fingerprints, and SHA-512 digest were checked. Modified-fingerprint
copies were rejected. The exact blocks in mutual-claims.txt match the two .asc files.
Both hardware cards also passed encryption/decryption round-trip tests.
The old certificate has not been revoked by this rotation.

The new private keys were generated inside the YubiKey. This package contains
public certificates and signatures only.

Public rotation record: https://github.com/backrunner/BackRunner/tree/main/pgp
