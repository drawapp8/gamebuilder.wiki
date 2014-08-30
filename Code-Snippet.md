 * 1.Control The Ball With Pointer Event.

 > onPointerUp Of UIScene

```
var dt = (Date.now() - this.pointerDownTime)/1000;
var dx = this.getMoveAbsDeltaX();
var dy = this.getMoveAbsDeltaY();
var vx = Physics.toMeter(dx)/dt;
var vy = Physics.toMeter(dy)/dt;

var body = this.findChildByName("ui-circle-ball").body;
var speed = new b2Vec2(vx, vy);
body.SetLinearVelocity(speed);
```