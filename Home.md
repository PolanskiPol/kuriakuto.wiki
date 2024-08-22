## Index

# What is Kuriakuto?
Kuriakuto is a Godot plugin that adds reactivity to the Godot game engine in a similar way to popular JavaScript frontend frameworks, in particular Vue.

# Why should I use Kuriakuto?
Kuriakuto has been developed to save time when dealing with tons of values that should have some effect when they change. Instead of dealing with signals, you can simply create a KResource and sync it where ever you need it.

### Practical example
Let's say that you have a Health component to determine the player's health.

```gdscript
class_name Health
extends Node

@export var max_health : int = 100

@onready var health : int = 100

func damage(amount : int) -> void:
    health -= amount

func heal(amount : int) -> void:
    health += amount
``` 

You want to connect the **health** property to the UI so it shows the current health of the player. To do so, you could create a reference to the Health component inside the Health UI node and make a signal in the Health component to know when the health was updated.

```gdscript
# Health component
class_name Health
extends Node

signal health_changed(new_health : int) # Signal to update the UI

@export var max_health : int = 100

@onready var health : int = 100

func damage(amount : int) -> void:
    health -= amount
    health_changed.emit(health)

func heal(amount : int) -> void:
    health += amount
    health_changed.emit(health)
```

```gdscript
# Health UI
extends ProgressBar

@export var health_component : Health

func _ready() -> void:
    health_component.health_changed.connect(Callable(func(health : int) -> void:
        value = health
    ))
```

This is a good way to connect the Health component to the UI, but this method is kind of slow and tedious. Imagine that you want to connect the Health component to other nodes; or worse, imagine that you want to connect the health to dinamically instanced nodes, now you have to keep track of your player where ever you are instancing a new node!

With Kuriakuto, making these connections is fast and easy. Let's rewrite the Health example to use Kuriakuto instead.
```gdscript
# Health component - Now with Kuriakuto
class_name Health
extends Node

@export var max_health : int = 100

# A new KValue with the name "player_health" is created.
# Now, we will be able to use this KValue anywhere inside our scene.
# This way, we can disregard the health_changed signal from the previous example.
@onready var health : KValue = KValue.new("player_health", 100)

func damage(amount : int) -> void:
    # We can't modify the health property directly since it's a KValue and not an int.
    # Instead, we modify its .value property.
    health.value -= amount

func heal(amount : int) -> void:
    # We can't modify the health property directly since it's a KValue and not an int.
    # Instead, we modify its .value property.
    health.value += amount
```

```gdscript
# Health UI - Now with Kuriakuto
extends ProgressBar

func _ready() -> void:
    # KuriakutoCore is the Singleton that manages all reactivity.
    # By calling sync, we are syncing this ProgressBar .value property to the "player_health" KValue.
    # KD is a Singleton that holds all the KResources' names, it stands for KuriakutoDictionary.
    # This way you don't have to relay on "magic strings" and you can have KResource name autocompletion.
    KuriakutoCore.sync(self, "value", KD.player_health)
```

Changing a little how we manage the health inside Health component, we've made it infinitely easier to connect it with other nodes, saving a lot of precious time if you need to connect a value to more places.