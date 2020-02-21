## Basic Setup
Download the binary: https://www.vaultproject.io/downloads/

Launch the server in dev mode (no database needed, in-memory persistence):
```
./vault server -dev
```

The program output displays important credentials to authenticate with the server. The `vault` client has already been logged in so there is no need to use these. But if testing the go client or making API calls, these will be required:
```
Unseal Key: +55s6SW/FZ+YTKhH3dBGsH2lqx4iUvs3OukWudK6PpY=
Root Token: s.44H7AnfV36MOuuskEBJnHEAQ
```

Will use the same `vault` binary as the client program to interact with the server.

Point the client to the server with the credentials token:
```
export VAULT_ADDR='http://127.0.0.1:8200'
export TOKEN=s.44H7AnfV36MOuuskEBJnHEAQ
```

## Create Non-Root Access Tokens
Typical usage of the vault should NOT be done with the root token, which gives the client complete administrative access. More likely customers would configure tokens that are tied to specific access policies.

Define a policy with a file `apps-policy.hcl`:
```
# Read-only permit
path "secret/data/kaleidoSigningKey" {
  capabilities = [ "read" ]
}
```

Create the policy on the server:
```
$ vault policy write apps apps-policy.hcl
```

Then create a token with the access privilege as specified in the policy:
```
$ vault token create -policy="apps"
Key                  Value
---                  -----
token                s.GJ6iGVxAF1W0IXYSCOfxAri6
token_accessor       bjirbvWvDBNcUBJBIFkuoT3M
token_duration       768h
token_renewable      true
token_policies       ["apps" "default"]
identity_policies    []
policies             ["apps" "default"]
```

#### Corresponding Chainwall Configuration:
With the above setup, use the following configuration to access the secret:
```
"signers": {
  "signer1": {
    "hashiCorpVault": {
      "vaultUrl": "http://localhost:8200",
      "vaultToken": "s.GJ6iGVxAF1W0IXYSCOfxAri6",
      "secretPath": "secret/data/kaleidoSigningKey",
      "key": "value"
    }
  }
}
```

## Using Vault's Data Signing
Signing is supported with the `transit` secret engine. It must first be enabled.
```
$ vault secrets enable transit
Success! Enabled the transit secrets engine at: transit/
```

Use the transit engine to generate new signing keys. Note that the default key type is `aes256-gcm96` which is only for encryption/decryption. To generate a signing key, specify the `type: ecdsa-p256` parameter:
```
curl -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" -d '{"type":"ecdsa-p256"}' http://localhost:8200/v1/transit/keys/signingKey-1
```

You can list them:
```
$ curl -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" http://localhost:8200/v1/transit/keys -X LIST |jq
{
  "request_id": "15f87d0a-8465-9bd4-c3a8-44cc9e9f09de",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "keys": [
      "my-key1",
      "my-key2"
    ]
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

For details like public key:
```
$ curl -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" http://localhost:8200/v1/transit/keys/my-key2 |jq
{
  "request_id": "18aaea03-33e9-bb87-9d59-ff8bfd1e3f3f",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "allow_plaintext_backup": false,
    "deletion_allowed": false,
    "derived": false,
    "exportable": false,
    "keys": {
      "1": {
        "creation_time": "2020-02-14T15:29:24.645615-05:00",
        "name": "P-256",
        "public_key": "-----BEGIN PUBLIC KEY-----\nMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEDuv5joQsiAiiwkvxFWdwuT8hDl/Q\nAMpLqzYEOpPqA7mFx29ESyDeHj9cTapvli9Vs0JN3PIc78MyurINUOCNvA==\n-----END PUBLIC KEY-----\n"
      }
    },
    "latest_version": 1,
    "min_available_version": 0,
    "min_decryption_version": 1,
    "min_encryption_version": 0,
    "name": "my-key2",
    "supports_decryption": false,
    "supports_derivation": false,
    "supports_encryption": false,
    "supports_signing": true,
    "type": "ecdsa-p256"
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Use it to sign data:
```
$ curl -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" -d '{"input": "aGVsbG8gd29ybGQuCg=="}' http://localhost:8200/v1/transit/sign/my-key2 |jq
{
  "request_id": "466ce263-a2eb-e71b-8ee9-b8f4bab4b2ea",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "signature": "vault:v1:MEUCIQDorJmWf3MNsfwgww5oCipfxRPNI9hfxC69PiXOQWW0wgIgYiloF5U4NTj2MkxRgagI5AYrEGBuWA6GSRDzQVc0gdI="
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

## Saving Private Keys as Secrets
Create a secret entry in the vault to save the private key:
```
./vault kv put secret/kaleidoSigningKey value=0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267
```

Display the key:
```
$ ./vault kv get secret/kaleidoSigningKey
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
value    0xb84983def41610f50c0545b8679e3bb25cbbc0b56f271f962b1147e2bfb90267
```

#### Corresponding Chainwall Configuration:
With the above setup, use the following configuration to access the secret:
```
"signers": {
  "signer1": {
    "hashiCorpVault": {
      "vaultUrl": "http://localhost:8200",
      "vaultToken": "s.44H7AnfV36MOuuskEBJnHEAQ",
      "secretPath": "secret/data/kaleidoSigningKey",
      "key": "value"
    }
  }
}
```

>Note the extra `/data` segment in the path, which is the convention of the built-in `secret` path

## Deploy A Non-Dev Vault
Use the following minimalistic configuration for a non-dev vault server, and save as `config.hcl`:
```
storage "inmem" {}
  
listener "tcp" {
 address     = "127.0.0.1:8200"
 tls_disable = 1
}

"api_addr"="http://127.0.0.1:8200"
"plugin_directory" = "/Users/<username>/.vault.d/vault_plugins"
```

Start the server:
```
$ vault server -config=config.hcl
```

A non-dev server must be initialized to generate the unsealing keys and the root token:
```
$  ./vault operator init
Unseal Key 1: eaFFzG8GlnALXCC4ed3zElVEwD069A9HGdubRVfLF7q4
Unseal Key 2: bBihgEsi8K7jclduplkpQYuWHXVcywFZUqDyjUQG0HXP
Unseal Key 3: 4xynONQujxHptUa8L8Vj7O0iBgCwKkrMRxVtgT4apUhi
Unseal Key 4: gcMs+4MVksj939NDjCK4aoizaCPB9fz35YdlbgRFR+SH
Unseal Key 5: nsdsAnBjqLTfHuKsxJh8Q9hhWlh+caxPH3I9bqKz9h+8

Initial Root Token: s.LDxyeohQ8BfKDMdTAMgsMmw4
```

Next is to unseal the server using 3 out of the 5 key shards (because by default the threshold is 3):
```
$ ./vault operator unseal
```
This command must be run 3 times each time inputting a different key chards from the list displayed above.

The non-dev mode does not define a `kv` secret engine like the dev mode does. So after the server is successfully unsealed, enable a `kv` secret engine and mount to the path `secret`
```
$ ./vault secrets enable -path=secret kv
Success! Enabled the kv secrets engine at: secret/
```

>Note that unlike the dev mode, accessing the path created this way does not require the extra `/data` segment. So for both API calls and policies, use the path `/secret/<secret_name>` without the `/data`.

## Enabling The Ethereum Plugin
A separate OSS project enables a plugin to manage Ethereum wallets: https://github.com/immutability-io/vault-ethereum

Download the release binary for OSX or Ubuntu.

Copy the binary `vault-ethereum` to the plugins folder specified by the configuration file:
```
$ cp vault-ethereum /Users/<username>/.vault.d/vault_plugins
```

Generate a SHA256 hash for the server to verify the binary's authenticity:
```
$ export SHASUM256=$(shasum -a 256 "plugins/vault-ethereum" | cut -d' ' -f1)
```

Register the plugin with the vault server:
```
$ ./vault write sys/plugins/catalog/ethereum-plugin sha_256="${SHASUM256}" command="vault-ethereum"
Success! Data written to: sys/plugins/catalog/ethereum-plugin
```

Activate the plugin as a secret engine on the `/ethereum` path:
```
g$ ./vault secrets enable -path=ethereum -description="Ethereum Signing Wallet" -plugin-name=ethereum-plugin plugin
Success! Enabled the ethereum-plugin secrets engine at: ethereum/
```

### Interacting with the Ethereum Plugin
Point the plugin at the target blockchain in Kaleido (using the root token):
```
$ curl -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" -d '{"rpc_url":"https://zznybhqq48:eMVzeHoHf6weUW5X5-_-ZOydaRNveLwPenmbL2Q4KXo@zzrnrmkrih-zzov8s03mf-rpc.dev2.photic.io","chain_id":"61687103"}' -X PUT http://localhost:8200/v1/ethereum/config |jq
```

Create a new Ethereum account in the vault:
```
$  curl -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" -X LIST http://localhost:8200/v1/ethereum/accounts/ |jq
{
  "request_id": "56c31ef5-9757-1ff4-354e-3b18ecd8ea77",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "keys": [
      "key1"
    ]
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Inspect the key for the public address:
```
$  curl -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" http://localhost:8200/v1/ethereum/accounts/key1 |jq
{
  "request_id": "d7de0521-2e1b-5125-f099-7e09db6b611c",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "address": "0xa78e5cf2e708d1e0cd777f109fe670e96373a5bb",
    "balance": 0,
    "balance_in_usd": "0",
    "blacklist": null,
    "spending_limit_total": "0",
    "spending_limit_tx": "0",
    "total_spend": "0",
    "whitelist": null
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Reverse lookup the account key name given the address:
```
$  curl -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" http://localhost:8200/v1/ethereum/addresses/0xa78e5cf2e708d1e0cd777f109fe670e96373a5bb |jq
{
  "request_id": "12686f99-9a69-2967-5d1e-a3cbe36b6710",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "names": [
      "key1"
    ]
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

List all the Ethereum accounts:
```
$  curl -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" -X LIST http://localhost:8200/v1/ethereum/accounts/ |jq
{
  "request_id": "f63bc8cf-0cb3-714c-db6c-583c59785d3c",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "keys": [
      "key1",
      "key2"
    ]
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Use one of the accounts to sign a transaction:
```
$  curl -H "Content-Type: application/json" -H "Authorization: Bearer s.LDxyeohQ8BfKDMdTAMgsMmw4" http://localhost:8200/v1/ethereum/accounts/key1/sign-tx -d '{"data":"0x60fe47b10000000000000000000000000000000000000000000000000000000000000014","gas_limit":30791,"gas_price":0,"nonce":"0x0","address_to":"0xca0fe7354981aeb9d051e2f709055eb50b774087"}' |jq
{
  "request_id": "de4f172c-13c2-806e-8c32-e488db3864fa",
  "lease_id": "",
  "renewable": false,
  "lease_duration": 0,
  "data": {
    "address_from": "0xa78e5cf2e708d1e0cd777f109fe670e96373a5bb",
    "address_to": "0xca0Fe7354981AeB9d051e2F709055eB50B774087",
    "amount": "0",
    "amount_in_usd": "0",
    "gas_limit": "30791",
    "gas_price": "0",
    "signed_transaction": "0xf8ae808082784794ca0fe7354981aeb9d051e2f709055eb50b77408780b84a307836306665343762313030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030313484075a8aa2a0a5e850dd2c7e7ae5f093683eb9a6b18f3082e94417c5f57ee9307cc630138568a020ed2455d9ae8c4a970cb1969475eb63b7289e826168057995ec31fcd5fee946",
    "starting_balance": 0,
    "starting_balance_in_usd": "0",
    "total_spend": "0",
    "transaction_hash": "0x82d8fd612fac24ae301fe9d20de77dce8265c0d538ca690ec5111c107fabad24"
  },
  "wrap_info": null,
  "warnings": null,
  "auth": null
}
```

Use one of the keys to sign a contract deploy:
```
```