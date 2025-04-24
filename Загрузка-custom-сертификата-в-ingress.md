1) Создать сертификаты в нужном формате.

Пример формата:

ca.crt

```
-----BEGIN CERTIFICATE-----
MIIDhzCCAm+gAwIBAgIQJ84S+krRb7hEJpGh8CNefTANBgkqhkiG9w0BAQsFADBWMRMwEQYKCZIm
iZPyLGQBGRYDZGV2MRMwEQYKCZImiZPyLGQBGRYDYXBwMRQwEgYKCZImiZPyLGQBGRYEZGF0YTEU
MBIGA1UEAxMLZGF0YS1TUlYtQ0EwHhcNMjMwNTAyMTE0ODMyWhcNMjgwNTAyMTE1ODMxWjBWMRMw
EQYKCZImiZPyLGQBGRYDZGV2MRMwEQYKCZImiZPyLGQBGRYDYXBwMRQwEgYKCZImiZPyLGQBGRYE
ZGF0YTEUMBIGA1UEAxMLZGF0YS1TUlYtQ0EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIB
AQDC+nmWOvo92NQuSOM9YY7r9lcgPjiSHSqOf01SOrbXxWv8+DGPxg/gUcq2pNkVxeCt5eSHuz3n
ACbs2FKmWnxMxwjCbw+nIrZqKhfrV3+T1uaMd8VTbkQ9fPH4oJqBRonErYeIpuPEE/No0FTxkwxA
krHAy/+kqKedxVSfx7veC3wMl5Sg/oTdajLKZWAuaxjhGhkxFsbjGr4k18D/73W9LRlGvVK3V5Xb
6U4Q4vak5umW8dvbUJKrt8cE0g5Cx2GWG/V8+xdgPzJC13OtJHGUL9nSTa4n6Mc0Yg/H2neK3HC3
DdngYkMuQYD9TxrtBiOqfsUGORxZJoUKuhC8EGp5AgMBAAGjUTBPMAsGA1UdDwQEAwIBhjAPBgNV
HRMBAf8EBTADAQH/MB0GA1UdDgQWBBSnbfKzyZk0kFeHAx2m04qo/V+aWjAQBgkrBgEEAYI3FQEE
AwIBADANBgkqhkiG9w0BAQsFAAOCAQEANeKqxVxgjgZEVxNFhnsblB8Sh7y7/aDDGrrTK8W2TbEG
TkXJYFmPvtf6oDHaEs7ZaOZZlk0BYb654sOkCN7YV8VyItH3Utk+8s8Vk+DdhD1B+g9/BmYAMraJ
XoanbFkTRUowPuVzJtblF75auAYm85EI3YR2LKLB5l3zFClaEzs8jMfWoYIBXM4nNsKfLhcW9+m7
21+jj20Fm8rAgnCG8TyxBw30yIUHRPrxDPLE1MqWhKhTvb0Oa3xQDRnNyRrywMEQp3mjzKeeAOB+
3SLBLmTztEtpsLFxNBCUl9s1XgRb60xsgxTlZ1QIWMh/fqlLbrLRMNb2JIjdirxx7UAQ6Q==
-----END CERTIFICATE-----
```  

tls.crt

```
-----BEGIN CERTIFICATE-----

MIIFLzCCBBegAwIBAgITagAAAC75icSKxtB8SAAAAAAALjANBgkqhkiG9w0BAQsF
ADBWMRMwEQYKCZImiZPyLGQBGRYDZGV2MRMwEQYKCZImiZPyLGQBGRYDYXBwMRQw
EgYKCZImiZPyLGQBGRYEZGF0YTEUMBIGA1UEAxMLZGF0YS1TUlYtQ0EwHhcNMjQx
MDE3MTQwODU4WhcNMjYxMDE3MTQwODU4WjATMREwDwYDVQQDEwhlZG8tbXQtMTCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALjQ40kwuLfspi1hYSAnn7+o
mwXsjX0JZde4756u+OuV4l2Lumbo1bmNwAOlRyH57kJX/oKhSDKCSiE4+cCohH++
sR6aKzgIKCefi7TVrWXiuPh4GpqbRjmdFE7bWm9L1qL+x5VsLPqxmaniYAu9QaGN
kWaNYNEOBaeI1sq/wn9Cu1GsubpNNRGFqf65tSL8G0xjsJor5iSq/sQnryMxnXw/
gGdSdufBZtMMiYTuN76M5yTpZtsx+TVCKkOH41SgD/cpOfkMCOUP2glMA/6UTpse
v1Q93l2xKmSesPz5iop5YFCUPaXyEACutJSj/JtpIrbxceHLutmN37v7/twEXp0C
AwEAAaOCAjcwggIzMCEGCSsGAQQBgjcUAgQUHhIAVwBlAGIAUwBlAHIAdgBlAHIw
DgYDVR0PAQH/BAQDAgWgMBMGA1UdJQQMMAoGCCsGAQUFBwMBMB0GA1UdDgQWBBS4
6Y2LLraqhEOWGxf4a4OmIpfgfTAZBgNVHREEEjAQgghlZG8tbXQtMYcECnQpozAf
BgNVHSMEGDAWgBSnbfKzyZk0kFeHAx2m04qo/V+aWjCByQYDVR0fBIHBMIG+MIG7
oIG4oIG1hoGybGRhcDovLy9DTj1kYXRhLVNSVi1DQSxDTj1zcnYsQ049Q0RQLENO
PVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3Vy
YXRpb24sREM9ZGF0YSxEQz1hcHAsREM9ZGV2P2NlcnRpZmljYXRlUmV2b2NhdGlv
bkxpc3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCBwQYI
KwYBBQUHAQEEgbQwgbEwga4GCCsGAQUFBzAChoGhbGRhcDovLy9DTj1kYXRhLVNS
Vi1DQSxDTj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2Vydmlj
ZXMsQ049Q29uZmlndXJhdGlvbixEQz1kYXRhLERDPWFwcCxEQz1kZXY/Y0FDZXJ0
aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRob3JpdHkw
DQYJKoZIhvcNAQELBQADggEBACUhG+3ppitPDJOi7a9KP8Fso1BWG0hXeKvk+Uv3
LLXMcsZJKoOKgIUfDEYYGFCGff6RdONy5fC+ES5wRTXZaEtf7gupjz+zoN07mYua
Ozdg7hEAG4w5OeJEHRF+A8+c8AQs/2Crg4sZNt3nZGBowANLBHbjDGL4y9EDG7cI
U0m3JtslXw5Cq6AX7SmaxUP2gBV/h+g0++fTvvXUIMNEhJnEIjgfGp8yrN2Hfd6E
91LPUvBQtte3UY/u3WUTCNoy/Kpi3dHIEY6YJXd2rjOwQNdTYifmt1I3yhmdJCSA
8IpiogoJLeEzwA4oW9ViTaJ7bQGExxr4N4gDhI5VB//4J9Y=

-----END CERTIFICATE-----
```
  

tls.key
```
-----BEGIN RSA PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQC40ONJMLi37KYt
YWEgJ5+/qJsF7I19CWXXuO+ervjrleJdi7pm6NW5jcADpUch+e5CV/6CoUgygkoh
OPnAqIR/vrEemis4CCgnn4u01a1l4rj4eBqam0Y5nRRO21pvS9ai/seVbCz6sZmp
4mALvUGhjZFmjWDRDgWniNbKv8J/QrtRrLm6TTURhan+ubUi/BtMY7CaK+Ykqv7E
J68jMZ18P4BnUnbnwWbTDImE7je+jOck6WbbMfk1QipDh+NUoA/3KTn5DAjlD9oJ
TAP+lE6bHr9UPd5dsSpknrD8+YqKeWBQlD2l8hAArrSUo/ybaSK28XHhy7rZjd+7
+/7cBF6dAgMBAAECggEAWD6FB6FX0ZoRDoH8mhnRUPX0bzOvqxAdrI8E+sOY3wPF
/dyFuDVcNyjTkeoMuNBZTxwszbqselFzi8FknvTXrxciAvahxDNA2Qp47nNIQ+mp
YBoYudGCCmhSFgTufU28wj7clR/9qgW61T7dlT1cZQLvdgPzQl5rnL7dsBk3iQNH
w2ieYOc1gvKIJ4k7O4ibHevV8prbh6hqP7O3ImSw+lVa+IhoJvqwM3P995NB3Sze
Uj+JLu64XC0Q8F3l/Psi11YQXRuaoojLf5Wm1XOA+cE1yC7HJuBO+KzIjUJRv4m7
vhm1wti5NIGdRz/87u0qnIMoDJ2MCq9VNTMV0tM0EQKBgQDMLiq1aMjvp4EejsP+
MU/6CN+jPsJHqSC0YmEy+Hpha37/ueoxS/6wcwHk/G4mtWyIY3xzhPHXE5KAn5Sn
5Jyzq73rEnvyxln20h4ZDkoh5CnILknKTYf4lPCJdJ6gPGfqXT7ThnN2yHaqIX0E
n2F63txPlH5x+3AM+NeMyRWBwwKBgQDnuJhrDzRwAM9G/petBbvIdnnHJONE/pmw
HrUu/ILIff+VeXJYZaUBdZKIsEhbxhXWTbsiA47GYelpU3VjmV35i8eoaFi4Lz2k
lCOOoarjE0lEK1DKfGqYQxmTzLmPrUyhtDJ3Z4hRLxk7oH9ScUutIbJ3a0OXy8vR
Wc0lWm04HwKBgEM8TKoSSGDKqvUyFA5HlMuEUoiCKR3J7tAXuWQ8eKhN6rMxOJJl
MQhPxubtzSQICCZdhGTR+YVWl56tbhlfac6slkyreI94i7WAeZLMptLEPJID1B6/
KzBLc24ALiAb5ChD7mVfV/RcjN73SiDUjxgT/T5jasQEBWDwLKLasK9bAoGAVaKm
0YoA+xORhs84Br2DtIX0Y2CCjVD6Q1hV5VN0kdvexMLpOzn1TSDCUrmzRBdkopp/
egaOkUpGFKK/U1uumzbJRrepcggjY9tLeL7OhLTv8r1/UhXA3xyNK04RlcOZ+ni5
3d7pRfd9/8dExpcQPJ+jcPa3ODYc0PW7Fv7gNkkCgYBfQeHCYHACuYNlhJbZBIxo
rPXxklaq8aKOsqX/rJpItmaVhyyT1uyLeLAx8oiHUd1vvpx6jej1CuxWTankulLJ
sy8QCBQybN48notmKf5b1ssoPgcmVXlXGPyp8VKWFP0ZJLRK8eKMbkxhkzku2mhf
e7MynYu3x4mD8yo9krj7iA==

-----END RSA PRIVATE KEY-----
```

  

2) Создать секрет командой, где по порядку передаются аргументы: корневой сертификат, сертификат и ключ.

```bash

./load_cert.sh ca.crt tls.crt tls.key

```

3) Поменять имя секрета в ingress на default-custom-certs

```bash

kubectl edit ingress -n default default-gateway-ingress

```

было

```yaml
  tls:
  - hosts:
    - 10.116.41.163
    secretName: gw-ip-cert-secret
```

стало

```yaml
  tls:
  - hosts:
    - 10.116.41.163
    secretName: default-custom-cert
```

4) Поменять имя секрета в deployment.

```bash

kubectl edit deployment -n defaultefros-ingress-nginx-controller

```

было

```yaml

  containers:
      - args:
        - /nginx-ingress-controller
        - --publish-service=$(POD_NAMESPACE)/efros-ingress-nginx-controller
        - --election-id=ingress-controller-leader
        - --controller-class=k8s.io/ingress-nginx
        - --configmap=$(POD_NAMESPACE)/efros-ingress-nginx-controller
        - --default-ssl-certificate=edo/gw-ip-cert-secret
```

стало

```yaml
  containers:
      - args:
        - /nginx-ingress-controller
        - --publish-service=$(POD_NAMESPACE)/efros-ingress-nginx-controller
        - --election-id=ingress-controller-leader
        - --controller-class=k8s.io/ingress-nginx
        - --configmap=$(POD_NAMESPACE)/efros-ingress-nginx-controller
        - --default-ssl-certificate=edo/edo-custom-cert
```


load_cert.sh
```bash
#!/bin/bash
namespace="default"
rootcrtFile="${1:-ca.crt}"
crtFile="${2:-tls.crt}"
keyFile="${3:-tls.key}"

secret="default-custom-cert"

kubectl -n "$namespace" create secret tls "$secret" --key=$keyFile \
  --cert=$crtFile || (echo "Could not create $secret in namespace $namespace" && exit 1)
caContents=$(base64 -w0 $rootcrtFile)
kubectl -n "$namespace" patch secret "$secret" -p "{\"data\":{\"ca.crt\":\"${caContents}\"}}"
```