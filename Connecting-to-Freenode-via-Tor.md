Starting in version 2.18 glirc supports Freenode's Tor hidden service.

https://freenode.net/news/tor-online

https://github.com/kaniini/ecdsatool

```
servers:
  * name:           "fn-tor"
    hostname:       "freenodeok2gncmy.onion"
    sasl-username:  "example"
    sasl-ecdsa-key: ".config/glirc/sasl-ecdsa.pem"
    socks-host:     "127.0.0.1"
    socks-port:     9050
    tls:            yes-insecure
```

To connect you'll need to be running `tor` locally. The default address and port for tor to listen on is `127.0.0.1:9050`.

You'll need to use SASL with ECDSA specifically to authenticate yourself. This means you need `ecdsatool` in your path.

Create a private key file:
```
$ ecdsatool keygen ~/.config/glirc/sasl-ecdsa.pem
```

Register the resulting public key string printed to stdout with NickServ
```
/msg nickserv set pubkey BASE64_ENCODED_PUBKEY
```

TLS certificate checking must be disabled. Tor will be responsible for the security of this connection.