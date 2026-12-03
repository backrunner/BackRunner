# OpenPGP key rotation · 2026-12-03

我的 OpenPGP 密钥已切换为 RSA-4096，新消息和签名请使用新公钥。旧主密钥于 **2026-12-10 23:59（UTC+8）** 到期，即 **2026-12-10 15:59 UTC**。

My OpenPGP key has changed to RSA-4096. Please use the new public key for new messages and signatures. The old primary key expires on **2026-12-10 at 15:59 UTC**.

| | Primary fingerprint | Public certificate |
| --- | --- | --- |
| New / 新密钥 | `523423516EC1DB4BBE24D495E28C49FC1E5F08DE` | [new-public-key.asc](./new-public-key.asc) |
| Previous / 旧密钥 | `603C66EF997A579DE2E3014CE06B8067F7F8FD31` | [old-public-key.asc](./old-public-key.asc) |

RSA-4096 不是后量子算法。旧密钥此次仅设置到期时间，未撤销；旧私钥仍保留用于解密历史消息。

RSA-4096 is not a post-quantum algorithm. This rotation sets an expiration date for the old key without revoking it. The old private key is retained to decrypt earlier messages.

## 双向签名 / Mutually signed claims

- [旧密钥签署新指纹 / Old key signs the new fingerprint](./old-signs-new.asc)
- [新密钥签署旧指纹 / New key signs the old fingerprint](./new-signs-old.asc)
- [两份原始声明 / Both original signed claims](./mutual-claims.txt)

请先将旧主密钥指纹与你已有的可信记录比对，再分别验证两份签名。声明中的 `is hold by me.` 按原验证流程保留。

Compare the old primary fingerprint with your existing trusted record, then verify both signatures separately. The wording `is hold by me.` is preserved from the requested verification procedure.

```sh
gpg --import old-public-key.asc new-public-key.asc
gpg --no-auto-key-retrieve --status-fd 1 --verify old-signs-new.asc
gpg --no-auto-key-retrieve --status-fd 1 --verify new-signs-old.asc
```

`old-signs-new.asc` 的签名子密钥 / signing subkey: `6CE4B89025EF65A38EE6A28A586FB032492AEE7C`，所属主密钥 / primary key: `603C66EF997A579DE2E3014CE06B8067F7F8FD31`。

`new-signs-old.asc` 的签名及主密钥 / signing and primary key: `523423516EC1DB4BBE24D495E28C49FC1E5F08DE`。

两份签名均使用导出的公钥在隔离环境中验证通过，正文与指纹逐项比对；修改指纹后的副本验证失败。见 [verification.json](./verification.json)。

Both signatures passed verification in an isolated environment using only the exported public certificates. The exact text and full fingerprints were checked; copies with modified fingerprints were rejected. See [verification.json](./verification.json).

## 公钥与身份 / Public key and identity

- [keys.openpgp.org](https://keys.openpgp.org/vks/v1/by-fingerprint/523423516EC1DB4BBE24D495E28C49FC1E5F08DE)
- [Ubuntu Keyserver](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x523423516EC1DB4BBE24D495E28C49FC1E5F08DE)
- [Keyoxide](https://keyoxide.org/523423516EC1DB4BBE24D495E28C49FC1E5F08DE)
- [GitHub identity proof](https://gist.github.com/backrunner/ba16baf0ba777074160e04ba1f65a2e9)
- [@backrunner@pwp.space](https://pwp.space/@backrunner)
- [@backrunner@pari.cafe](https://pari.cafe/@backrunner)
