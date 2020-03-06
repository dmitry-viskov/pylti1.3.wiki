```shell
ssh-keygen -t rsa -b 4096 -m PEM -f jwtRS256.key
# Don't add passphrase
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
cat jwtRS256.key
cat jwtRS256.key.pub
```
(Taken from https://gist.github.com/ygotthilf/baa58da5c3dd1f69fae9)

You may do the same using Python and [pycryptodome](https://pypi.org/project/pycryptodome/) library:

```python
from Crypto.PublicKey import RSA

key = RSA.generate(4096)
private_key = key.exportKey()
public_key = key.publickey().exportKey()
```

Convert Public Key to JWKS using Python and [jwcrypto](https://pypi.org/project/jwcrypto/) library:

```python
import json
from jwcrypto.jwk import JWK

f = open("jwtRS256.key.pub", "r")
public_key = f.read()
f.close()

jwk_obj = JWK.from_pem(public_key.encode('utf-8'))
public_jwk = json.loads(jwk_obj.export_public())
public_jwk['alg'] = 'RS256'
public_jwk['use'] = 'sig'
public_jwk_str = json.dumps(public_jwk)
print(public_jwk_str)
```