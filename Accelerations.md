Anything listed here goes in the "accelerations" section like so
```
"accelerations": {
    "parameter": {
        ...
     },
    "other_parameter": {
        ...
     }
}
```
Accelerations are applied every tick, angles are measured in degrees, and all values default to zero unless stated otherwise.

# Basic Structure Example
Used for the majority of parameters here.
```
"parameter_name": {
      "cardinal_velocity": {
        "x": 0,
        "y": 0,
        "z":0
      },
      "angular_velocity": 1

}
```



# Types

* "initial": A Particles starting velocity does not increase or decrease on its own

* "additive": Extra velocity added per tick.

* "damping_forces": How fast a particle's velocity moves towards or away from zero, basically a velocity multiplier. Applies after any and all velocity changes

* "initial_random": See section

* "trig": See section


# Initial Random

The range in block distance in which a particle can spawn around the player.
Like the normal initial velocities it does not increase or decrease by itself.

Example
```
"initial_random": {
      "cardinal_velocity": {
        "min": {
          "x": -0.5,
          "y": -0.5,
          "z": -0.5
        },
        "max": {
          "x": 0.5,
          "y": 0.5,
          "z": 0.5
        }
      },
      "angular_velocity": {
        "min": -50,
        "max": 20
      }
    }
```

# Trigonometry

Useful for making wave like or circular motions.

Example
```
"trig": {
      "sine": {
        "speed": {
          "x": 0.5,
          "y": 0.0,
          "z": 0
        },
        "amplitude": {
          "x": 1.0,
          "y": 0.0,
          "z": 0
        }
      },
      "cosine": {
        "speed": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.5
        },
        "amplitude": {
          "x": 0.0,
          "y": 0.0,
          "z": 1.0
        }
      }
    }
```







