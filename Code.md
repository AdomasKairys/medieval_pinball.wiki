# Game Code

The game heavily relies on rigid body physics to work, but for more certain events to occur we do need some code.

## Environment

Environment is made using the path node that is dynamically converted into polygons at runtime (see _[curve_wall.gd](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/curve_wall.gd)_)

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

There are two types of bumpers: passive and active. Passive bumpers are static bodies with colliders and a physics material bounce set to 1. [Active bumpers](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/bumper.gd), on the other hand, have an Area2D node attached, allowing for collision detection. When hit, they push the ball in the opposite direction and change their sprite.

```
func _on_area_2d_body_entered(body: Node2D) -> void:
	if not body.is_in_group("Player") and body is not RigidBody2D:
		return
	_default_sprite.texture = on_hit_texture
	var direction = (body.global_position - global_position).normalized()
	body.apply_impulse(-direction*bounce_impulse)
```

Additionally, active bumpers change their sprite upon being hit (as shown on the third line in the code block above) and reset one second after exiting the area. It’s a simple approach to add responsiveness, but it works.

```
func _on_hit_timeout():
	_default_sprite.texture = default_texture

func _on_area_2d_body_exited(body: Node2D) -> void:
	if body.is_in_group("Player"):
		_timer.start(hit_duration)
```

## Plunger

[The plunger](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/plunger.gd) is an AnimatableBody2D controlled by code. It operates by detecting player input (in this case, the down arrow key) and using parallel tweens to prime the plunger and squash the sprite. When the player releases the button, the plunger is launched using tweens as well.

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

Like plungers, [flippers](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/flipper.gd)are AnimatableBody2D objects. However, unlike plungers, they don't use tweens. Instead, input detection and rotation are handled in the __physics_process function. Flipper rotation is adjusted using the _lerp_angle function, with the rotation direction depending on the flipper's position (left or right).

```
func _physics_process(delta) -> void:
	if Input.is_action_pressed(_action):
		rotation = lerp_angle(rotation, rotation_max*PI/180*_rotation_dir, flippper_rotation_speed*delta)
	else:
		rotation = lerp_angle(rotation, rotation_min*PI/180*_rotation_dir, flippper_rotation_speed*delta)
```

## Objectives and Awarding Points

Bumpers aren't the only way to earn points. There are also trigger areas (Area2D) that award the player a certain number of points upon entry, breakable objectives that give points on collision and upon breaking, and collectible objectives that provide a large number of points but disappear after collision.

Most [simple objectives](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/objective.gd) (trigger areas) have this script attached to them, including bumpers.

```
func _on_body_entered(body: Node2D) -> void:
	GameManager.increase_score(points)
```

[Breakable objective](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/breakable.gd) has a bit more going on. Just like bumpers, it bounces the player off in the opposite direction but gets destroyed after a certain number of hits.

```
func _on_area_2d_body_entered(body: Node2D) -> void:
	if not body.is_in_group("Player") and body is not RigidBody2D:
		return
	_current_hit_count += 1
	
	var direction = (body.global_position - global_position).normalized()
	body.apply_impulse(-direction*bounce_impulse)
	
	if _current_hit_count > hit_count and not _is_destroyed: 
		_is_destroyed = true
		GameManager.increase_score(break_score)
		call_deferred("_disable_node")
		return
	GameManager.increase_score(hit_score)
```

Destruction needs to be done during idle period so we use _call_deferred_ function for that.

```
func _disable_node():
	process_mode = Node.PROCESS_MODE_DISABLED
	hide()
```

[Collectible objectives](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/pickable.gd) are similar to simple trigger objectives, with the main difference being that they are temporary and disappear after being picked up. When collected, a short animation is played using tweens.

```
func _on_body_entered(body: Node2D) -> void:
	if not body.is_in_group("Player") and body is not RigidBody2D or _is_hit:
		return
	_is_hit = true
	print(_is_hit)
	GameManager.increase_score(points)
	_default_sprite.texture = on_hit_texture
	if _tween: _tween.kill()
	_tween = create_tween().set_parallel(true)
	_tween.set_trans(_tween.TRANS_CUBIC)
	_tween.set_ease(_tween.EASE_IN)
	_tween.tween_property(self, "position", position+Vector2(0,-400), animation_up_duration)
	_tween.tween_property(self, "rotation", TAU, animation_up_duration).from(0)
	_tween.chain().tween_property(self, "position", position+Vector2(0,4000), animation_down_duration)
```

## Game and Score Manager

The game uses a [singleton](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/singeltons/game_manager.gd) to store and update the player's score and high score. The high score is saved to a file, allowing it to persist across multiple game sessions.

```
func _save() -> void:
	var config_file := ConfigFile.new()
	config_file.set_value("Player", "_high_score", _score)
	# Error handling

func _load() -> void:
	var config_file := ConfigFile.new()
	# Error handling
	_high_score = config_file.get_value("Player", "_high_score", 0)
```

When the score changes a signal is emitted so that the ui could be updated. 

```
func increase_score(points: int):
	_score += points
	if _score > _high_score:
		_high_score = _score
	emit_signal("score_changed")
```

When the player falls in the pit, a script (_[middle_gutter.gd](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/middle_gutter.gd)_) attached to the node calls the game manager singleton to emit a signal and end the game.

The [game controller](https://github.com/AdomasKairys/medieval_pinball/blob/main/scripts/game_controller.gd) handles UI updates by connecting to signals emitted by the game manager.

