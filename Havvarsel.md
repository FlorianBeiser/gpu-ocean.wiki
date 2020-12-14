For the researchers in the Havvarsel project, access could be granted to the GPU nodes of MET. Follow the subsequent instructions:

## Requirements 

- User account at MET
- Google Authenticator App
- [Pritunl Client](https://client.pritunl.com/#install)

## Connecting

1. Start Pritunl Client using the given PIN and the one-time password (OTP) from Google Authenticator App
2. Further documentation can be found on [dokit.met.no](https://dokit.met.no) or especially [PPI](https://dokit.met.no/brukerdok/post-processing_infrastructure?s[]=ppi)
3. Connect to the GPU nodes in two steps. First, to VGL servers at MET using the LDAP password
```
ssh <username>@vglserver2.met.no
```
and then to the GPU node using the LDAP password
```
ssh <username>@gpu-0<number>.ppi.met.no
```