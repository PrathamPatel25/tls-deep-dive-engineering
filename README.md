# 🔐 Transport Layer Security (TLS) — Complete Reference Guide

> One‑stop reference for understanding **TLS internals, performance, and best practices**. Written for engineers, DevOps, and networking learners.

---

- [🔐 Transport Layer Security (TLS) — Complete Reference Guide](#-transport-layer-security-tls--complete-reference-guide)
  - [1. Introduction \& History](#1-introduction--history)
    - [Origins](#origins)
    - [Evolution Timeline](#evolution-timeline)
    - [What TLS Protects](#what-tls-protects)
    - [DTLS (Datagram TLS)](#dtls-datagram-tls)
  - [2. Three Core Security Services](#2-three-core-security-services)
    - [2.1 Encryption](#21-encryption)
    - [2.2 Authentication](#22-authentication)
    - [2.3 Data Integrity](#23-data-integrity)
  - [3. TLS Handshake](#3-tls-handshake)
    - [Full Handshake (2‑RTT)](#full-handshake-2rtt)
    - [Handshake Optimizations](#handshake-optimizations)
      - [TLS False Start](#tls-false-start)
      - [Session Resumption](#session-resumption)
  - [4. Key Exchange Mechanisms](#4-key-exchange-mechanisms)
    - [4.1 RSA (Legacy)](#41-rsa-legacy)
    - [4.2 Diffie‑Hellman (Preferred)](#42-diffiehellman-preferred)
  - [5. Performance Fundamentals](#5-performance-fundamentals)
    - [Asymmetric vs Symmetric Crypto](#asymmetric-vs-symmetric-crypto)
    - [Modern Reality](#modern-reality)
  - [6. ALPN (Application Layer Protocol Negotiation)](#6-alpn-application-layer-protocol-negotiation)
    - [Problem](#problem)
    - [Solution](#solution)
  - [7. SNI (Server Name Indication)](#7-sni-server-name-indication)
    - [Problem](#problem-1)
    - [Solution](#solution-1)
    - [Limitation](#limitation)
  - [8. Session Resumption](#8-session-resumption)
    - [Session IDs (Stateful)](#session-ids-stateful)
    - [Session Tickets (Stateless)](#session-tickets-stateless)
  - [9. Chain of Trust \& CAs](#9-chain-of-trust--cas)
    - [Trust Model](#trust-model)
    - [Certificate Transparency](#certificate-transparency)
  - [10. Certificate Revocation](#10-certificate-revocation)
    - [CRL (Certificate Revocation List)](#crl-certificate-revocation-list)
    - [OCSP](#ocsp)
    - [OCSP Stapling (Recommended)](#ocsp-stapling-recommended)
  - [11. TLS Record Protocol](#11-tls-record-protocol)
    - [Record Structure](#record-structure)
    - [Implications](#implications)
  - [12. Optimization Strategies](#12-optimization-strategies)
    - [Key Practices](#key-practices)
    - [CDN \& Edge Termination](#cdn--edge-termination)
  - [13. Security Best Practices](#13-security-best-practices)
    - [HTTPS Everywhere](#https-everywhere)
    - [Let’s Encrypt](#lets-encrypt)
    - [HSTS](#hsts)
    - [HPKP (Advanced / Risky)](#hpkp-advanced--risky)
  - [14. Quick Reference](#14-quick-reference)
    - [Handshake RTTs](#handshake-rtts)
    - [Checklist](#checklist)
  - [15. Key Takeaways](#15-key-takeaways)
  - [Source](#source)

---

## 1. Introduction & History

### Origins

- **SSL (Secure Sockets Layer)** developed by Netscape for secure e‑commerce
- Goal: **encryption, authentication, integrity**
- Operates above **TCP**, below application protocols (HTTP, SMTP, etc.)

![TLS](/assets/TLS.svg)

### Evolution Timeline

- **SSL 2.0** – First public version (insecure)
- **SSL 3.0** – Major improvements
- **TLS 1.0** (RFC 2246, 1999)
- **TLS 1.1** (RFC 4346, 2006)
- **TLS 1.2** (RFC 5246, 2008)
- **TLS 1.3** – Modern design (1‑RTT / 0‑RTT)

### What TLS Protects

**Observers can see:**

- Endpoints
- Encryption type
- Traffic frequency & size

**Observers cannot:**

- Read data
- Modify data

### DTLS (Datagram TLS)

- TLS for **UDP** (RFC 6347)
- Preserves datagram behavior
- Used in WebRTC, VoIP

---

## 2. Three Core Security Services

### 2.1 Encryption

- Prevents eavesdropping
- **Asymmetric crypto** → handshake
- **Symmetric crypto** → data transfer

### 2.2 Authentication

- Verifies identity using **certificates**
- Client authenticates server (default)
- Optional client authentication
- Prevents spoofing

### 2.3 Data Integrity

- Prevents tampering
- Uses **MAC / HMAC**
- Each TLS record is verified

---

## 3. TLS Handshake

![TLS Handshake](/assets/TLS%20Handshake.svg)

### Full Handshake (2‑RTT)

1. TCP handshake
2. **ClientHello** (versions, ciphers, extensions)
3. **ServerHello** (chosen cipher, certificate)
4. Key exchange
5. Finished messages
6. Secure channel established

### Handshake Optimizations

#### TLS False Start

- Send data before handshake fully completes
- Requires **forward secrecy ciphers**
- Used by modern browsers

#### Session Resumption

- Reuse previous session parameters
- Works for returning clients
- Cuts handshake to **1‑RTT**

---

## 4. Key Exchange Mechanisms

### 4.1 RSA (Legacy)

- Client encrypts session key using server public key
- ❌ No forward secrecy
- ❌ Private key compromise breaks past sessions
- Being deprecated

### 4.2 Diffie‑Hellman (Preferred)

- Shared secret never transmitted
- Provides **Perfect Forward Secrecy (PFS)**
- Uses ephemeral keys
- Secure even if server key leaks

---

## 5. Performance Fundamentals

### Asymmetric vs Symmetric Crypto

- Asymmetric: slow, handshake only
- Symmetric: fast, bulk data

```bash
openssl speed ecdh
openssl speed aes
```

### Modern Reality

- TLS <1% CPU overhead
- Minimal memory use
- No special hardware needed

---

## 6. ALPN (Application Layer Protocol Negotiation)

### Problem

- Multiple protocols over port 443
- HTTP upgrade causes extra RTT

### Solution

- Client advertises supported protocols
- Server selects one
- Happens inside TLS handshake

**Examples:** HTTP/1.1, HTTP/2, gRPC

---

## 7. SNI (Server Name Indication)

### Problem

- Multiple TLS sites on one IP

### Solution

- Client sends hostname in **ClientHello**
- Server selects correct certificate

### Limitation

- Older clients (XP, old Android) lack support

---

## 8. Session Resumption

### Session IDs (Stateful)

![Session Resumption](/assets/Session%20Resumption.svg)

- Server stores session data
- Faster reconnects
- Harder at scale (cache sharing)

### Session Tickets (Stateless)

- Session stored on client (encrypted)
- Easier scaling
- Requires shared server keys

**Best Practice:** Enable both

---

## 9. Chain of Trust & CAs

![Chain of Trust](/assets/Chain%20of%20Trust.svg)

### Trust Model

![Trust Model](/assets/Trust%20Model.svg)

- Root CA → Intermediate CA → Site Certificate
- Browsers ship with trusted roots

### Certificate Transparency

- Public logging of certificates
- Detects mis‑issuance

---

## 10. Certificate Revocation

### CRL (Certificate Revocation List)

- Large lists
- Slow, often outdated

### OCSP

- Real‑time status checks
- Adds latency
- Privacy issues

### OCSP Stapling (Recommended)

- Server attaches OCSP response
- Faster, private, secure

---

## 11. TLS Record Protocol

### Record Structure

![TLS Record Protocol](/assets/TLS%20Record%20Protocol.svg)

- Header (5 bytes)
- Encrypted payload (≤16KB)
- MAC / padding

### Implications

- Full record needed before decryption
- Record size impacts latency & CPU

---

## 12. Optimization Strategies

### Key Practices

- Enable session resumption
- Use forward secrecy ciphers
- Optimize record sizes
- Minimize certificate chain
- Enable OCSP stapling

### CDN & Edge Termination

- Reduce RTT
- Faster TLS handshakes

---

## 13. Security Best Practices

### HTTPS Everywhere

- Protects integrity & privacy
- Enables modern browser features

### Let’s Encrypt

- Free, automated certificates
- ACME protocol

### HSTS

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

- Forces HTTPS
- Prevents downgrade attacks

### HPKP (Advanced / Risky)

- Pins certificates
- Misconfiguration can brick site

---

## 14. Quick Reference

### Handshake RTTs

- Full: 2‑RTT
- Resumed: 1‑RTT
- TLS 1.3: 1‑RTT / 0‑RTT

### Checklist

- Forward secrecy
- Session resumption
- OCSP stapling
- HSTS
- Optimized cert chain

---

## 15. Key Takeaways

- Always use modern TLS versions
- Prefer Diffie‑Hellman over RSA
- Security and performance align
- TLS is no longer expensive

## Source

- O’Reilly Media — _High Performance Browser Networking_
- Author: Ilya Grigorik
- Chapter: 4 (Transport Layer Security (TLS))

---

**End of Notes**
