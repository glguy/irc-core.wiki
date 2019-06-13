Starting in version 2.18 glirc supports Freenode's Tor hidden service.

freenode provides [instructions](https://freenode.net/kb/answer/chat#accessing-freenode-via-tor) for connecting to it via Tor.

# Example server configuration

```
servers:
  * name:            "fn-tor"
    hostname:        "ajnvpgl6prmkb7yktvue6im5wiedlz2w32uhcwaamdiecdrfpwwgnlqd.onion"
    socks-host:      "127.0.0.1"
    socks-port:      9050
    sasl-username:   "glguy"
    tls-client-cert: "certificate.pem" # or sasl-ecdsa-key: "sasl-ecdsa.pem"
    tls:             yes-insecure
    tls-pubkey-fingerprint:
      "E0:1B:31:80:56:D9:78:C4:\
      \2B:2D:3F:B2:DB:81:AB:03:\
      \15:59:BF:04:7E:31:E8:60:\
      \5F:98:07:A1:BB:8F:A3:0D"
```

Note that the certificate freenode's server uses will not pass hostname validation, so we disable that with `tls: yes-insecure`. However we can pin the public-key fingerprint ourselves to ensure we connect to the correct server.

# Starting Tor

To connect you'll need to be running `tor` locally. The default address and port for tor to listen on is `127.0.0.1:9050`.

# Authenticating yourself

To connect to freenode via Tor you'll need to use a SASL mechanism other than PLAIN to authenticate. The easiest to configure is EXTERNAL using a client-side certificate. The other choice is to use ECDSA.

## EXTERNAL authentication

1. [Create a self-signed certificate](https://freenode.net/kb/answer/certfp#connecting-to-freenode-with-your-certificate)
2. [Add fingerprint to NickServ](https://freenode.net/kb/answer/certfp#add-your-fingerprint-to-nickserv)
3. Set `tls-client-cert` to path to certificate.

## ECDSA authentication

To use this mechanism you'll need `ecdsatool` in your path.

https://github.com/kaniini/ecdsatool

Create a private key file:
```
$ ecdsatool keygen ~/.config/glirc/sasl-ecdsa.pem
```

Register the resulting public key string printed to stdout with NickServ
```
/msg nickserv set pubkey BASE64_ENCODED_PUBKEY
```

Set `sasl-ecdsa-key: "sasl-ecdsa.pem"`