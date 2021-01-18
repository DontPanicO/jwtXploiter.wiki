### JWA

JWA stands for Json Web Algorithms and it's a standard defined by RFC7518.
It defines crpytographic algorithms to be used for JWS (Json Web Signature),
JWE (Json Web Encryption) and JWK (Json Web Key). The table below is an
extract of RFC7518, describing all algorithms supported by JWTs and as well,
by jwtXploiter. For more informations refers to RFC7518.


   +--------------+-------------------------------+
   | "alg" Param  | Digital Signature or MAC      |
   | Value        | Algorithm                     |
   +--------------+-------------------------------+
   | HS256        | HMAC using SHA-256            |
   | HS384        | HMAC using SHA-384            |
   | HS512        | HMAC using SHA-512            |
   | RS256        | RSASSA-PKCS1-v1_5 using       |
   |              | SHA-256                       |
   | RS384        | RSASSA-PKCS1-v1_5 using       |
   |              | SHA-384                       |
   | RS512        | RSASSA-PKCS1-v1_5 using       |
   |              | SHA-512                       |
   | ES256        | ECDSA using P-256 and SHA-256 |
   | ES384        | ECDSA using P-384 and SHA-384 |
   | ES512        | ECDSA using P-521 and SHA-512 |
   | PS256        | RSASSA-PSS using SHA-256 and  |
   |              | MGF1 with SHA-256             |
   | PS384        | RSASSA-PSS using SHA-384 and  |
   |              | MGF1 with SHA-384             |
   | PS512        | RSASSA-PSS using SHA-512 and  |
   |              | MGF1 with SHA-512             |
   | none         | No digital signature or MAC   |
   |              | performed                     |
   +--------------+-------------------------------+

