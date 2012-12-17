## Software license
Options:
  * GPL
  * LGPL
  * Apache

To be clarified before we start to write code as a team.

## Network protocol
Options:
  * Protocol
    * [Websockets](http://www.websocket.org/)
    * Websockets with [WAMP](http://wamp.ws/)
    * HTTP / HTTPS standard GET/POST
    * HTTP / HTTPS long polling
  * Ports
    * Standard ports (80/443)
    * Non-standard ports

Risks:
  * Anything outside of standard HTTP(s) GET/POST could cause problems with some mobile providers
  * Using standard ports means that we can share the host with an unrelated web server

To reduce the risks with the providers, we could also support several protocols, and use standard GET/POST as a fallback.

Links:
  * http://blog.hekkers.net/2012/12/09/websockets-and-mobile-network-operators/

## Server
Where is the server hosted ?

Requires clarification with Greencity


