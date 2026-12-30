# vesager-crypto

The encryption module behind [Gizli mesaj](https://www.vesager.com/secret-message), the one-time encrypted note tool of [Vesager](https://www.vesager.com).

`crypto.ts` is the same file the site uses. It runs in the browser, relies only on the Web Crypto API and has no dependencies. It contains no server code.

## How it works

1. The browser generates a random 256-bit key and encrypts the note with AES-256-GCM.
2. The server stores the ciphertext. The key goes into the part of the link after the `#` sign, which browsers do not send to the server.
3. The recipient's browser takes the key from the link and decrypts the note locally.

### Without a password

```
fragment key (256-bit, random)
  └─ HKDF-SHA256, info "vesager-v1:final-key:no-password"
       └─ AES-256-GCM key
```

### With a password

```
password
  └─ PBKDF2-SHA256, 600,000 iterations, 16-byte random salt
       └─ HKDF-SHA256
            ├─ encryptionContribution  info "vesager-v1:password-subkey:encryption"
            └─ serverVerifier          info "vesager-v1:password-subkey:server-verifier"

fragment key || encryptionContribution
  └─ HKDF-SHA256, info "vesager-v1:final-key:with-password"
       └─ AES-256-GCM key
```

Each note uses a new random 96-bit IV. The HKDF salt is empty; the input already has high entropy.

### Format version

The stored ciphertext and password salt start with the version they were produced with.

| Version | Prefix | Difference |
|---|---|---|
| v1 | none | Notes created before the version was recorded. They can still be opened |
| v2 | `v2.` | Same methods and parameters. The version is authenticated with the ciphertext (AES-GCM additional data, `vesager-note:v2`), so changing or removing the prefix makes decryption fail |

The salt has its own prefix because the password is processed before the ciphertext is requested from the server. For a version it does not know, the module throws `UnsupportedVersionError`.

The `vesager-v1` part of the HKDF labels names the key derivation, not the note format.

## What the server sees

| Data | Sent to the server |
|---|---|
| Ciphertext, IV, password salt | Yes |
| `serverVerifier` | Yes. Stored as a bcrypt hash and used only to check the password and count wrong attempts |
| Fragment key | No |
| Password | No |
| `encryptionContribution` | No |

## Threat model

**Protected against**

- Someone who obtains a copy of the database. Without the link, the ciphertext cannot be decrypted, whether or not a password was set.
- Changes to the stored ciphertext. AES-GCM rejects modified data, so the note does not open.
- Someone who has the link but not the password. Vesager deletes the note after five wrong attempts. This limit is enforced by the server, not by this module.

**Not protected against**

- Someone who sees the full link of a note that has no password. The link contains the key, so the note is as safe as the channel used to send it. Send the password through a different channel.
- Someone who has both the link and a copy of the database. If the note has no password, they can decrypt it. If it has one, they can guess it offline without the attempt limit; PBKDF2 slows this down but does not make a weak password safe. Vesager's database backups are kept for seven days, so the ciphertext of a deleted note can remain in a backup for up to that long.
- Malicious software or browser extensions on the sender's or the recipient's device.
- A server that delivers altered code. The page is loaded from vesager.com on each visit, so its users also rely on the site serving the published code.
- A recipient who copies the note after opening it.

Integrity checking shows that a note was not changed. It does not prove who wrote it.

## Quantum computers

The module uses only symmetric and hash-based methods: AES-256-GCM, HKDF-SHA256 and PBKDF2-SHA256. It does not use RSA or elliptic curves, the methods that a large quantum computer is expected to break. The best known quantum attack roughly halves the effective key strength of a symmetric cipher, and a 256-bit key keeps a wide margin under that estimate.

This covers the module only, not the TLS connection or the channel used to send the link.

## Usage

```ts
import { sealNote, openNote, fragmentKeyToString, fragmentKeyFromString } from "./crypto";

const { payload, fragmentKey } = await sealNote("Hello");
const key = fragmentKeyToString(fragmentKey); // goes after the # sign

const text = await openNote(payload, fragmentKeyFromString(key));
```

With a password:

```ts
import { sealNote, openNote, derivePasswordKeyMaterial, generatePasswordSalt } from "./crypto";

const salt = generatePasswordSalt();
const { encryptionContribution, serverVerifier } = await derivePasswordKeyMaterial("password", salt);

const { payload, fragmentKey } = await sealNote("Hello", encryptionContribution);
const text = await openNote(payload, fragmentKey, encryptionContribution);
```

Store the salt with `passwordSaltToString` and read it back with `passwordSaltFromString`.

`openNote` throws if the key or the password is wrong, or if the data was changed.

## Reporting a security issue

Write to desk@newehi.com. Please do not open a public issue for a vulnerability.

## License

[MIT](LICENSE)
