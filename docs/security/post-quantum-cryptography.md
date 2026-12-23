# Post-quantum cryptography: ML-KEM, RSA and PBKDF2

Each section starts with a story a 12-year-old can follow, then a short "grown-up note" with the technical version.

## 1. Why should anyone care?

You write a secret note, lock it in a box and send it to a friend. A sneaky kid can't open the box today, but they can make a copy of it and keep it. Years later they might get a super machine that opens that kind of lock, and then they read your old secret.

So if a secret has to stay secret for a long time, it needs a better lock now.

**Grown-up note:** The super machine is a large quantum computer. Nobody has one that can break today's encryption yet. The risk is called "harvest now, decrypt later": attackers record encrypted data today and decrypt it once such a computer exists. Post-quantum cryptography (PQC) means algorithms that run on normal computers and are designed to resist quantum attacks.

## 2. The cast

| In the story | Real name | What it does |
|---|---|---|
| Your secret note, `"Vishal"` | Plaintext | The thing you want to protect |
| A Pokemon card that works as a key | AES data key (DEK) | Locks the note in a box |
| Your backpack | Database or message | Carries the locked pieces |
| A safe with a mail slot | RSA | Anyone can drop the card in, only the owner can take it out |
| A secret-handshake machine | ML-KEM | Invents a new secret and a puzzle box that only the owner can solve |
| A blender for secrets | KDF, such as HKDF | Turns the handshake secret into a key for one job |
| A zipper pouch | AES-GCM or AES key wrap | Locks the Pokemon card |
| A password stretcher | PBKDF2 | Makes guessing a password slow |

## 3. Why two locks?

You could lock the note straight away with whatever your friend gave you. Instead you do it in two steps:

1. Lock the note with a brand-new Pokemon card.
2. Lock the Pokemon card so that only the right person can get it.

This helps in three ways. The card lock (AES) is very fast, even for a huge note. To let a second friend in, you lock another copy of the card and leave the note alone. To change your own lock, you only re-lock the card.

**Grown-up note:** This is called envelope encryption. The data encryption key (DEK) encrypts the data. A key encryption key (KEK) encrypts the DEK.

## 4. RSA: the old mail-slot safe

Your friend hands out a safe with a mail slot. You push your Pokemon card through the slot, and only your friend has the key to open the safe.

It is simple and it has worked for decades. The problem is that a big enough quantum computer could work out your friend's private key just by studying the safe.

**Grown-up note:** RSA is safe against normal computers when the key is large enough, because factoring huge numbers is very hard for them. Shor's algorithm on a large quantum computer can factor them. Elliptic-curve methods (ECDH, ECDSA) fall to it too.

## 5. ML-KEM: the secret-handshake machine

ML-KEM has no mail slot. You can't put your Pokemon card into it.

You give the machine your friend's public key, and it gives you two things:

- a secret handshake (`shared_secret`), which you keep
- a puzzle box (`kem_ciphertext`), which you send

Your friend uses their private key to solve the puzzle box and gets the same secret handshake. The handshake itself never travels.

Then you blend the handshake into a wrapping key, lock your Pokemon card with it in the zipper pouch, and send the pouch along with the puzzle box.

**Grown-up note:** ML-KEM is a key encapsulation mechanism (KEM), standardized by NIST as FIPS 203. It is based on lattice math problems that have no known efficient quantum attack. The shared secret is 32 bytes. For ML-KEM-768 the public key is 1,184 bytes and the ciphertext is 1,088 bytes, much bigger than elliptic-curve keys.

The shared secret is already a strong symmetric key. Running it through a KDF is still recommended, because it ties the key to one purpose and lets you mix in a classical secret (see section 9).

## 6. PBKDF2: the password stretcher

A password like `pikachu123` is easy to guess. PBKDF2 makes the computer do a lot of extra work every time it turns a password into a key. You wait a moment once. A thief who tries millions of passwords waits that moment millions of times.

It only slows guessing down. A very weak password is still weak.

**Grown-up note:** PBKDF2 is a password-based key derivation function. It has no public or private key, so it can't replace RSA or ML-KEM. Use a random salt and a high iteration count. Argon2id is a newer choice that also costs the attacker a lot of memory.

## 7. Side by side

| | RSA | ML-KEM | PBKDF2 |
|---|---|---|---|
| Job | Encrypting keys, signatures | Agreeing on a new secret | Making a key from a password |
| Can it take your AES key directly? | Yes (RSA-OAEP) | No, use KDF and then AES wrap | No |
| Quantum risk | Broken by Shor's algorithm | Designed to resist it | Shor's does not apply |

**Grown-up note:** Grover's algorithm speeds up guessing in general. In theory it roughly halves the security bits of a symmetric key, so AES-256 still has about 128 bits of security. It doesn't rescue a weak password, which was guessable already.

## 8. Saving your note for yourself

```mermaid
flowchart LR
    A["Note: Vishal"] --> C["ciphertext"]
    B["New AES DEK"] --> C

    PK["Your ML-KEM public key"] --> D["Encapsulate"]
    D --> E["kem_ciphertext (puzzle box)"]
    D --> F["shared_secret"]
    F --> G["HKDF"] --> H["Wrapping key (KEK)"]
    B --> I["Wrap DEK with KEK"]
    H --> I
    I --> J["wrapped_aes_key"]

    C --> DB[("Database (backpack)")]
    E --> DB
    J --> DB
```

To read it back:

1. Load `ciphertext`, `kem_ciphertext` and `wrapped_aes_key`.
2. Decapsulate `kem_ciphertext` with your private key to get `shared_secret`.
3. Run the same KDF to get the wrapping key, then unwrap the DEK.
4. Decrypt `ciphertext` with the DEK. You get `"Vishal"`.

## 9. Sharing your note with a friend

The steps are the same, but you use your friend's public key.
<details>
  <summary>diagram</summary>

  ![Sequence diagram: your device encrypts "Vishal" for a friend with ML-KEM, and the friend's device decrypts it](../../assets/images/pqc_mermaid.png)

</details>


```mermaid
sequenceDiagram
    participant You as Your device
    participant Friend as Friend's device

    Friend->>You: My ML-KEM public key
    Note over You: Check the key is really theirs
    You->>You: Encrypt "Vishal" with a new DEK
    You->>You: Encapsulate(friend's public key)
    You->>You: KDF(shared_secret), then wrap the DEK
    You->>Friend: ciphertext, kem_ciphertext, wrapped_aes_key, metadata
    Friend->>Friend: Decapsulate, KDF, unwrap DEK, decrypt
```

Watch out for two things:

- **Is it really your friend's key?** A sneaky kid could hand you their own key and pretend. Compare key fingerprints in person, or check a signature (ML-DSA is the post-quantum signature standard).
- **Can you still open it?** If you wrap the DEK only for your friend, you can't read the note again. Store a second wrapped copy for your own public key.

**Grown-up note:** Real systems often use a hybrid: a classical exchange (such as X25519) and ML-KEM together, with both secrets fed into the KDF. The result stays safe as long as either one holds.

## 10. On Android (API 30 to 37)

Android Keystore is the phone's strongbox for keys. Keys inside it can be used but not copied out.

| Android version | Post-quantum support in Keystore |
|---|---|
| 11 to 16 (API 30 to 36) | None. RSA, EC and AES only |
| 17 (API 37) | ML-DSA signatures (ML-DSA-65 and ML-DSA-87). ML-KEM is on Google's roadmap |

So if you need ML-KEM in an app today, it runs in a library (for example Bouncy Castle) or on your server. A library's ML-KEM private key sits in your app's memory while it is used, which is weaker than a key that never leaves secure hardware. You can encrypt the stored private key with a Keystore AES key.

ML-KEM is also not a drop-in replacement for `Cipher.ENCRYPT_MODE` with RSA. You need encapsulate or decapsulate, then a KDF, then AES.

**Store enough to upgrade later.** Keep these with each record: format version, KEM algorithm, KDF info, nonces/IVs, `kem_ciphertext`, `wrapped_aes_key` and `ciphertext`. When algorithms change, your app can read the old format and write the new one.

## 11. Quick recap

- Note locked by a new AES key. AES key locked for the right person.
- RSA lets you put the key in the box, but quantum computers could break it.
- ML-KEM makes a new shared secret instead, and you use that to lock the key.
- PBKDF2 is for passwords, a different job.
- Check whose public key you are using.

## Read more

- [FIPS 203: ML-KEM standard (NIST)](https://csrc.nist.gov/pubs/fips/203/final)
- [Security for the quantum era: implementing PQC in Android](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/)
- [Post-quantum security on Android: from hardware to applications](https://blog.google/security/post-quantum-security-on-android/)
- [Android Keystore system](https://developer.android.com/privacy-and-security/keystore)
- [General cryptography notes](cryptography.md)
