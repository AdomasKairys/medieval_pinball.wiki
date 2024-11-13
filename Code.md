# Game Code

The game heavily relies on rigid body physics to work, but for more certain events to occur we do need some code.

## Environment

Environment is made using path node and dynamically converted into polygons at runtime (_curve_wall.gd_)

```
func _ready() -> void:
	var curve = $Path2D.curve
	var polygon = curve.get_baked_points()
	
	$Polygon2D.polygon = polygon
	$Line2D.points = polygon
	
	$CollisionPolygon2D.polygon = polygon
```

Physics material bounce for walls is set to zero

## Bumpers

There are two types of bumpers: passive and active.
Passive bumpers are just static bodies with colliders and physics material bounce set to 1. 

Active bumpers additionally have an area2d node attached to them. This allows for collision detection on which the ball is pushed in the opposite direction and the sprite is changed.

```
func _on_area_2d_body_entered(body: Node2D) -> void:
	if not body.is_in_group("Player") and body is not RigidBody2D:
		return
	_default_sprite.texture = on_hit_texture
	var direction = (body.global_position - global_position).normalized()
	body.apply_impulse(-direction*bounce_impulse)
```

Additionally, active bumpers change sprite on hit (third line in the above code block) and reset one second after exiting the area. A naïve way of adding responsiveness, but it works.

```
func _on_hit_timeout():
	_default_sprite.texture = default_texture

func _on_area_2d_body_exited(body: Node2D) -> void:
	if body.is_in_group("Player"):
		_timer.start(hit_duration)
```

## Plunger

Plunger is an AnimatableBody2D and it is moved using code. 
It works by detecting palyers input press (in this case down arrow) and using parallel Tweens to prime the plunger and squash the sprite. When the player releases the button the plunger is lauched using tweens as well.

```
func _input(event: InputEvent) -> void:
	if event.is_action("ui_down"):
		if _tween: _tween.kill()
		_tween = create_tween().set_parallel(true)
		_tween.set_trans(_tween.TRANS_LINEAR)
		_tween.set_process_mode(_tween.TWEEN_PROCESS_PHYSICS)
		if event.is_pressed():
			_tween.set_ease(_tween.EASE_IN)
			_tween.tween_property(self, "position", _start_pos+Vector2(0, prime_distance), 1/prime_speed)
			_tween.tween_property($PlungerSprite, "scale",  _start_sprite_scale - Vector2(0, squash_scale), 1/prime_speed)
		else:
			_tween.tween_property(self, "position", _start_pos, 1/launch_speed)
			_tween.tween_property($PlungerSprite, "scale",  _start_sprite_scale, 1/launch_speed)
```

## Flippers

Like plungers, flippers are AnimatableBody2D, but unlike plunger it does not use tweens. Instead, the input detection and rotation is done in the __physics_process_ function. Flipper rotation is changed using _lerp_angle_ method where the rotation direction depends on flipper position (left or right).

```
func _physics_process(delta) -> void:
	if Input.is_action_pressed(_action):
		rotation = lerp_angle(rotation, rotation_max*PI/180*_rotation_dir, flippper_rotation_speed*delta)
	else:
		rotation = lerp_angle(rotation, rotation_min*PI/180*_rotation_dir, flippper_rotation_speed*delta)
```