GameBuilder use box2dweb(http://code.google.com/p/box2dweb/) as physics engine, programming manual is here: http://www.box2dflash.org/docs/2.1a/reference/

In the event handler, you can access box2d body object via this.body(if it is a physics body).

There are two physics events:

* onBeginContact(body)
  
  When current body contact other body.

* onEndContect(body)

  When current body end contact other body.


