# Game code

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
	if body.is_in_group("Player") and body is RigidBody2D:
		_default_sprite.texture = on_hit_texture
		var direction = (body.global_position - global_position).normalized()
		body.apply_impulse(-direction*100)
```

Additionally, active bumpers change sprite on hit (third line in the above code block) and reset one second after exiting the area. A naïve way of adding responsiveness, but it works.

## Launcher
