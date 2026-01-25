  * name:        "fn"
    hostname:    "chat.freenode.net"
    nick:        "mynick"
    sasl:
      mechanism: plain -- this line is optional
      username:  "myaccount"
      password:  "mypassword"

    sasl:
      username: "myaccount"
      password: command: ["security", "find-generic-password", "-s", "Freenode", "-w"]

/msg NickServ SET PUBKEY <THEPUBLICKEY>

  * name:        "fn"
    hostname:    "chat.freenode.net"
    nick:        "mynick"
    sasl:
      mechanism: plain -- this line is optional
      username:  "myaccount"
      password:  "mypassword"

    sasl:
      username: "myaccount"
      password: command: ["security", "find-generic-password", "-s", "Freenode", "-w"]

/msg NickServ SET PUBKEY <THEPUBLICKEY>


  * name:          "fn"
    hostname:      "chat.freenode.net"
    nick:          "myaccount"
    sasl:
      mechanism:   ecdsa-nist256p-challenge
      username:    "myaccount"
      private-key: "path/to/key.pem"

/msg NickServ CERT ADD

  * name:          "fn"
    hostname:      "chat.freenode.net"
    nick:          "myaccount"
    sasl:
      mechanism:   ecdsa-nist256p-challenge
      username:    "myaccount"
      private-key: "path/to/key.pem"

/msg NickServ CERT ADD <CERTIFICATEFINGERPRINT>

  * name           : "fn"
    hostname       : "chat.freenode.net"
    nick           : "mynick"
    sasl-username  : "myaccount"
    tls            : yes
    tls-client-cert: "path/to/cert.pem"
    tis-client-key : "path/to/key.pem"   -- optional if key is stored in cert file