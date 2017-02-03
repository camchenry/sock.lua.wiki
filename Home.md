Welcome to the sock.lua wiki!

# Changelog

0.2.1
-----

* Fixed bitser not being required using relative location

0.2.0
-----
* Added custom serialization support
   * Added [Client:setSerialization](http://camchenry.com/sock.lua/#Client:setSerialization)
   * Added [Server:setSerialization](http://camchenry.com/sock.lua/#Server:setSerialization)
* Changed all 'emit' functions to 'send'
   * `Client:emit` is now `Client:send`
   * `Server:emitToAll` is now `Server:sendToAll`
   * `Server:emitToAllBut` is now `Server:sendToAllBut`
* Added new [Server:sendToPeer](http://camchenry.com/sock.lua/#Server:sendToPeer) function

0.1.0
-----
* Initial release
