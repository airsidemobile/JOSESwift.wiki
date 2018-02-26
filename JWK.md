## Contents

- [Primer](#primer)
- [Usage](#usage)

## Primer

A [JSON Web Key (JWK)](https://tools.ietf.org/html/rfc7517) is a JSON data structure that represents a cryptographic key.

#### Example

The following JSON object represents an RSA public key.

``` javascript
{
    "kty":"RSA",
    "n": "0vx7a...qDKgw",
    "e":"AQAB",
    "alg":"RS256",
    "kid":"2011-04-29"
}
```

### JWK Set

A *JWK Set* is a JSON object that represents a set of JWKs. It has a `”keys”` member. The value of this member is an array of JWKs.

#### Example

``` javascript
{
    "keys": [
        {
            "kty":"RSA",
            "n": "0vx7a...qDKgw",
            "e":"AQAB",
            "alg":"RS256",
            "kid":"2011-04-29"
        },
        {
            "kty":"RSA",
            "n": "agoeb...pJzKn",
            "e":"AQAB"
        }
    ]
}
```