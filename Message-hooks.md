Message hooks are Haskell modules that can affect the meaning and rendering of IRC messages.

# buffextras

The `buffextras` hook works with the ZNC [buffextras](http://wiki.znc.in/Buffextras) module to view the buffextras metadata messages as native events.

Enable this hook by adding a `message-hooks` section to your configuration:

```
servers:
  * hostname: "example.com"
    message-hooks:
      * "buffextras"
```