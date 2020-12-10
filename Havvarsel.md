In order to connect the GPU nodes of MET: 

## Requirements 

- User account at MET
- Google Authenticator App
- [Pritunl Client](https://client.pritunl.com/#install)

## Connecting

1. Start Pritunl Client using the given PIN and the one-time password (OTP) from Google Authenticator App
2. Further documentation can be found on [dokit.met.no](dokit.met.no)
3. Connect to the GPU node using the LDAP password
```
ssh <username>@gpu-0<number>.ppi.met.no
```