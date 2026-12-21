# Post-quantum cryptography inventory

Scanned 2026-12-21 at commit `2e88fd8` (branch `main`).

## Result

**No encryption a quantum computer will break was found.** Zero findings.

| Band | Entries | Upgraded | Open, fixable in code | Need a person |
| ---- | ------- | -------- | --------------------- | ------------- |
| High | 0 | 0 | 0 | 0 |
| Medium | 0 | 0 | 0 | 0 |
| Low | 0 | 0 | 0 | 0 |

The repository currently holds one file, `README.md` (2 lines, no code or configuration).
Nothing needed upgrading, so no code was changed.

## How it was scanned

- Pattern scan of every text file in the repository (1 file scanned; only `.git` skipped),
  covering 21 pattern groups: RSA, ECDSA, ECDH/X25519, EdDSA, Diffie-Hellman, DSA, other
  public-key schemes, JOSE/JWT signature and encryption algorithms, JWKs, identity
  (OAuth/OIDC/SAML/WebAuthn), TLS groups, ciphers and versions, SSH algorithms, VPNs, cloud
  key specs, certificate tooling (`openssl req`, `keytool`, `certbot`, ...), release and
  code signing, dependency manifests, and post-quantum algorithms already in use.
- Key and certificate files (`*.pem`, `*.key`, `*.crt`, `*.pfx`, ...): none present.
- Dependency manifests and lockfiles: none present.
- Manual review of all six areas (application code, identity and tokens, transport and
  configuration, keys/certificates/infrastructure, dependencies and runtimes, build and
  release signing): nothing present in this repository.

Not in scope: running systems, servers, IIS hosts, certificates installed on machines, and
other repositories. A scan of source only shows what is committed here.

## Policy for future code in this repository

Quantum computers are expected to break RSA, ECDSA, EdDSA, ECDH/X25519, Diffie-Hellman and
DSA. Traffic recorded today can be decrypted later ("harvest now, decrypt later"), so key
exchange is the urgent part; signatures matter from the day forgery becomes practical.

1. **Key exchange (TLS, SSH, VPN): use hybrid post-quantum groups.**
   - TLS: prefer `X25519MLKEM768` (X25519 + ML-KEM-768, FIPS 203), keeping `X25519` as
     fallback for older clients. OpenSSL 3.5+ supports and offers it by default.
   - SSH: prefer `mlkem768x25519-sha256` (OpenSSH 9.9+; the default since OpenSSH 10.0) or
     `sntrup761x25519-sha512`.
2. **Signatures: plan for ML-DSA (FIPS 204)**, or SLH-DSA (FIPS 205) for long-lived roots
   and release signing. Until clients support them, keep RSA-2048+ or ECDSA P-256 and make
   verification code able to accept both old and new algorithms.
3. **Do not add new RSA/ECC-only designs** for anything that protects data that must stay
   confidential for years. Use a library or platform default; never implement primitives.
4. **Never commit private keys** or `.pfx`/`.key` files. Record a key's type and location,
   not its contents.
5. Expect larger sizes: ML-KEM/ML-DSA keys, ciphertexts and signatures are much bigger than
   ECC ones (check header, cookie, token and column limits).

## Notes for the IIS self-signed certificate workflow (`make_cert.sh` in WSL)

The current workflow creates self-signed RSA-2048 / SHA-256 server certificates for IIS
with OpenSSL. That script is not in this repository, so it was not scanned or changed.

- **Keep issuing RSA-2048 (or ECDSA P-256) certificates for IIS for now.** Windows/IIS and
  most browsers do not yet accept ML-DSA server certificates in TLS, so an ML-DSA-only
  certificate would break clients. The certificate signature is the lower-urgency part:
  forging it needs a quantum computer at connection time, and short-lived self-signed certs
  can be re-issued once support arrives.
- **The urgent part is key exchange.** Enable hybrid ML-KEM key exchange where the server
  and clients support it. Check current Microsoft documentation for Schannel/IIS support of
  `X25519MLKEM768` on your Windows Server version before relying on it; until then,
  terminating TLS on a proxy built with OpenSSL 3.5+ (e.g. nginx) in front of IIS is an
  option.
- **Trying ML-DSA in a lab (OpenSSL 3.5+ only):**
  ```bash
  openssl version   # must be 3.5.0 or later
  openssl req -x509 -newkey mldsa65 -keyout lab-mldsa.key -out lab-mldsa.crt \
    -days 30 -nodes -subj "/CN=lab.example.local"
  openssl s_client -connect <host>:443 -groups X25519MLKEM768   # check hybrid key exchange
  ```
  These commands were not run during this scan (the scanning machine had OpenSSL 3.0, which
  lacks ML-DSA/ML-KEM). Key generation and rotation stay with the certificate owner.

This document is an aid to a migration, not a certification.
