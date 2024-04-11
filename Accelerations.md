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





