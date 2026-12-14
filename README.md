# flyauth-cpp

FlyAuth licensing for C++ (Windows x64). License key login, HWID lock, ECDSA P-256
response verification (`sig2`), freshness (`ts` + `cnonce_e`) against replay.

**Full guide with the complete compilable example:**
https://flyauth.app/docs/guide-licensing-cpp.php

```cpp
// g++ main.cpp -lcurl -lcrypto -lssl
static const char* API = "https://flyauth.app/api/v1/";

// 1. login: key -> session
std::string body = post(std::string("action=login&app=") + APP +
                        "&key=" + key + "&hwid=" + hwid + "&cnonce=" + cnonce);

// 2. verify sig2 (ECDSA P-256, server key — never ships in your binary)
//    and check ts <= 120 s, cnonce_e == your cnonce. Only then trust the body.

// 3. read fields: {"valid":1,"expires":1893456000,"level":1,...}
```

## Guarantees

- Fake license servers are cryptographically impossible (asymmetric `sig2`, public key below).
- Replay impossible: signed `ts` window + per-request nonce echoed in the signed body.
- Compromised `api_secret` alone can't mint valid responses.

FlyAuth public key (ECDSA P-256), same value as in the API docs:

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAELwATMON9H5pp1rhlZFDAlPITImTy
ZT9t9Uv9LoUIPUiP3XAjLfueD/vJ4L+Ja5Jmek+HrK6UPQhdb7xUgFunYQ==
-----END PUBLIC KEY-----
```

## Repository status

Reference example mirrored from the official guide. The repo tracks example updates,
issue reports and C++ integration questions — open an issue for anything that doesn't
compile or verify as documented.

- Docs: https://flyauth.app/docs/
- Issues: https://github.com/flyauth/flyauth-cpp/issues
- Website: https://flyauth.app
