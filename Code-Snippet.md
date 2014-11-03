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

 * 2.Play sound effect when body contact.

 > onOpen Of UIScene
```
this.loadSoundEffect("contact", "http://bcs.duapp.com/gresources/sounds%2F%E6%8A%80%E8%83%BD%E9%9F%B3%E6%95%88%2F15%E6%AF%92%2F%E6%AF%92%E6%B0%94%E7%81%B5%E5%8A%9B%E7%B1%BB%E6%B3%95%E6%9C%AF3-mcx20070517.wav");
```

 > onBeginContact Of Body

```
this.playSoundEffect("contact");
```

 * 3.Create Shape At Runtime.

 > onClick Of UIScene

```
var ball = this.findChildByName("ui-circle-ball").clone();
ball.setPosition(point.x, point.y);
this.addChild(ball);
```

 * 4.Re-play the game.

 > onClick Of UIButton

```
this.getWindow().resetGame();
```

 * 4.Move the scene

 > onMoved Of UISprite

```
var scene = this.getWindow();
scene.setOffset(this.x - 40);
```

 * 5.Use tween to move sprite

 > onOpen Of UIScene

```
var sprite = this.findChildByName("ui-sprite");
var timerID = 0;
var p0 = { x: 0 };
var width = this.w;
var t0 = new TWEEN.Tween(p0)
    					.to({ x: width }, 2000)
						.delay(1000)
						.easing(TWEEN.Easing.Elastic.InOut)
						.onUpdate(function() {
                            sprite.setPosition(p0.x, sprite.y);
                            sprite.postRedraw();
						})
						.onComplete(function() {
							sprite.setPosition(0, 100);
                            clearInterval(timerID);
						});
t0.start();          
timerID = setInterval(function() {
    TWEEN.update();     
}, 16)          
```