The vault is design to keep sensitive information such as private keys. It provides policy based access control for flexible administration. If the client is co-located with the vault server behind the company firewall, using this capability is compliant to secure architectures.

### Using the vault client
Create a secret entry in the vault to save the private key:
```
./vault kv put secret/signingKeys key1=0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267
```

Display the key:
```
$ ./vault kv get secret/signingKeys
====== Metadata ======
Key              Value
---              -----
created_time     2020-02-12T21:01:13.71642Z
deletion_time    n/a
destroyed        false
version          2

==== Data ====
Key      Value
---      -----
key1    0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267
```

### Using the REST API
The same operations can be performed using the vault's REST API.

Creating a secret to save the private key:
```
$  curl -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"data":{"key1":"0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267"}}' -X POST http://localhost:8200/v1/secret/data/signingKeys |jq
{
  "request_id": "84ee8086-dffd-e9ef-c815-7da164b6e13a",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "created_time": "2020-03-08T15:01:54.232915Z",
    "deletion_time": "",
    "destroyed": false,
    "version": 3
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Reading back the private key:
```
$ curl -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" http://localhost:8200/v1/secret/data/signingKeys |jq
{
  "request_id": "ac12f924-aeef-da53-3976-04aee37b9668",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "data": {
      "key1": "0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267"
    },
    "metadata": {
      "created_time": "2020-03-08T14:53:18.726887Z",
      "deletion_time": "",
      "destroyed": false,
      "version": 1
    }
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```
>Note the extra `/data` segment in the path, which is the convention of the built-in `kv` secret engine

