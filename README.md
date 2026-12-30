# Awesome JSON Web Token (JWT) [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated list of awesome libraries and resources about JSON Web Token (JWT), a standard JSON structure, compact, URL-safe means of representing properties (claims) to be transferred between two parties.

## Contents

- [JWT Libraries](#jwt-libraries)
    - [C#](#c)
    - [Elixir](#elixir)
    - [Golang](#golang)
    - [Java](#java)
    - [JavaScript](#javascript)
    - [PHP](#php)
    - [Python](#python)
    - [Ruby](#ruby)
    - [Rust](#rust)
- [Resources](#resources)
    - [Specifications](#specifications)
    - [Draft Specifications](#draft-specifications)
    - [Websites](#websites)
- [Use Cases](#use-cases)
- [Security Testing Tools](#security-testing-tools)
- [JWT Alternatives](#jwt-alternatives)

---

## JWT Libraries

### C#

- [jose-jwt](https://github.com/dvsekhvalnov/jose-jwt) - Minimallistic zero-dependency library for generating, decoding and encryption JSON Web Tokens.

### Elixir

- [joken](https://github.com/joken-elixir/joken) - Encoding and decoding library for Elixir, with pluggable claim validation.
- [guardian](https://github.com/ueberauth/guardian) - Elixir auth framework using JWT.

### Golang

- [go-jose/go-jose](https://github.com/go-jose/go-jose) - An implementation of JOSE standards (JWE, JWS, JWT) in Go forked from initially developed by Square.
- [golang-jwt/jwt](https://github.com/golang-jwt/jwt) - A popular and actively maintained go implementation of JSON Web Tokens.

### Java

- [com.auth0:java-jwt](https://github.com/auth0/java-jwt) - Java implementation of JSON Web Token (JWT) developed by Auth0.

### JavaScript

- [fast-jwt](https://github.com/nearform/fast-jwt) - JSON Web Token implementation used by Fastify official JWT plugin.
- [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) - A JavaScript implementation of JSON Web Token maintained by Auth0.

### PHP

- [firebase/php-jwt](https://github.com/firebase/php-jwt) - A simple library to encode and decode JSON Web Tokens (JWT) in PHP maintained by Firebase team.
- [LexikJWTAuthenticationBundle](https://github.com/lexik/LexikJWTAuthenticationBundle) - Symfony bundle to handle JWT authentication.

### Python

- [PyJWT](https://github.com/jpadilla/pyjwt/) - JSON Web Token implementation in Python.
- [python-jose](https://github.com/mpdavis/python-jose) - Implementation of the JOSE specifications (JWS, JWE, JWK, JWA) in Python.

### Ruby

- [jwt](https://github.com/jwt/ruby-jwt) - A Ruby implementation of the JSON Web Token (JWT) standard.

### Rust

- [jsonwebtoken](https://github.com/Keats/jsonwebtoken) - Creation and decoding library for Rust.

## Resources

### Specifications

- [JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519) - JWT specifications used for different tokens.
- [JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068) - JWT format and validation specifications in the context of OAuth 2.0.
- [JSON Web Key (JWK)](https://datatracker.ietf.org/doc/html/rfc7517) - JavaScript Object Notation (JSON) data structure that represents a cryptographic key. 
- [JSON Web Key (JWK) Thumbprint](https://datatracker.ietf.org/doc/html/rfc7638) - Specifications for computing a hash value over a JWK for its unique identification.
- [JSON Web Encryption (JWE)](https://datatracker.ietf.org/doc/html/rfc7516) - Specifications for JWE which represents encrypted content using JSON-based data structures.
- [JSON Web Signature (JWS)](https://datatracker.ietf.org/doc/html/rfc7515) - Specifications for JWS which represents content secured with digital signatures.
- [JSON Web Algorithms (JWA)](https://datatracker.ietf.org/doc/html/rfc7518) - Specifications for the cryptographic algorithms and identifiers used by JWS, JWE and JWK.
- [Security Event Token (SET)](https://datatracker.ietf.org/doc/html/rfc8417) - This specification profiles the use of JWT for the purpose of issuing Security Event Tokens (SETs).
- [JSON Web Token Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725) - Security considerations and recommendations for implementing and using JWTs.
- [JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://datatracker.ietf.org/doc/html/rfc7523) - Specifies how to use tokens for OAuth 2.0 client authentication and authorization grants.
- [ML-DSA for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE)](https://datatracker.ietf.org/doc/html/rfc9964) - Defines how to use the post-quantum ML-DSA digital signature algorithm with JOSE and COSE.
- [Fully-Specified Algorithms for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE)](https://datatracker.ietf.org/doc/html/rfc9864) - Defines fully-specified cryptographic algorithm identifiers and deprecates polymorphic ones.
- [Token Status List (TSL)](https://datatracker.ietf.org/doc/html/rfc10100) - Defines a mechanism to convey the status, such as revocation or suspension, of tokens secured by JOSE or COSE.

### Draft Specifications

- [Selective Disclosure for JWTs (SD-JWT)](https://datatracker.ietf.org/doc/draft-ietf-oauth-selective-disclosure-jwt/) - Specification for selective disclosure of JWT elements.

### Websites

- [jwt.io](https://jwt.io/) - Reference website crafted by Auth0 (Okta).
- [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) - Registry listing all registered claims used in JWT.
- [JWT & JWE Debugger](https://www.authgear.com/tools/jwt-jwe-debugger) - In-browser Open-Source JWT/JWE debugger, with examples, encryption and decryption.

## Use Cases

*Real-world profiles and applications built on top of tokens.*

- [SPIFFE JWT-SVID](https://spiffe.io/docs/latest/spiffe-specs/jwt-svid/) - Defines how SPIFFE workload identities are encoded and validated as short-lived bearer tokens.

## Security Testing Tools

- [jwt_tool](https://github.com/ticarpi/jwt_tool) - A toolkit for validating, forging, scanning and tampering JWTs.
- [jwt-hack](https://github.com/hahwul/jwt-hack) - A tool for hacking and testing JWT tokens, supporting various attack vectors and token analysis.
- [JWTop](https://github.com/cerberauth/jwtop) - A toolkit for developers to decode, verify, generate, sign, crack, and exploit JWTs.

## JWT Alternatives

- [Biscuit](https://www.biscuitsec.org/) - An authorization token with decentralized verification, offline attenuation and strong security policy enforcement based on a logic language.
- [PASETO](https://paseto.io/) - Platform-Agnostic Security Tokens (PASETO) is a secure alternative to JWT that focuses on simplicity and security.

## Contributing

Your contributions are always welcome! Please take a look at the [contribution guidelines](https://github.com/cerberauth/awesome-jwt/blob/main/CONTRIBUTING.md) first.
