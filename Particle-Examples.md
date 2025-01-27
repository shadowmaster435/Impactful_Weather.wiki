# Using All Parameters.

```
{
  "type": "default",
  "particle_parameters": {
    "collides_with_world": true,
    "remove_on_ground": true,
    "max_age": 100,
    "horizontal_size": 0.1,
    "vertical_size": 0.025,
    "amount": 1,
    "scale": 0.5
  },
  "sprite": {
    "frame_time": 4,
    "frames": [
      "biomeparticleweather:1",
      "biomeparticleweather:2",
      "biomeparticleweather:3"
    ],
    "random": false
  },
  "spawn_parameters": {
    "spawn_conditions": {
      "is_solid": true,
      "biome": {
        "is": [
          "minecraft:plains"
        ],
        "isnt": [
          "minecraft:jungle"
        ]
      },
      "below": {
        "is": [
          "minecraft:air"
        ],
        "isnt": [
          "minecraft:netherrack"
        ]
      }
    },
    "spawn_range": {
      "min": {
        "x": -4,
        "y": -4,
        "z": -4
      },
      "max": {
        "x": 4,
        "y": 4,
        "z": 4
      }
    }
  },
  "accelerations": {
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
    },
    "constant": {
      "cardinal_velocity": {
        "x": -0.1,
        "y": -0.05,
        "z": 0.1
      },
      "angular_velocity": 12
    },
    "additive": {
      "cardinal_velocity": {
        "x": 0,
        "y": 0.005,
        "z": 0
      },
      "angular_velocity": 4
    }
  },
  "trig": {
    "sine": {
      "speed": {
        "x": 0.5,
        "y": 0,
        "z": 0
      },
      "amplitude": {
        "x": 1,
        "y": 0,
        "z": 0
      }
    },
    "cosine": {
      "speed": {
        "x": 0,
        "y": 0,
        "z": 0.5
      },
      "amplitude": {
        "x": 0,
        "y": 0,
        "z": 1
      }
    }
  }
}
```

# Downward Accelerator
```
{
  "type": "default",
  "particle_parameters": {
    "max_age": 100,
    "amount": 1
  },
  "sprite": {
    "frames": [
      "biomeparticleweather:atexture"
    ]
  },
  "accelerations": {
    "additive": {
      "cardinal_velocity": {
        "y": -0.05
      }
    }
  }
}
```
# Upward Spiral
```
{
  "type": "default",
  "particle_parameters": {
    "max_age": 100,
    "amount": 1
  },
  "sprite": {
    "frames": [
      "biomeparticleweather:atexture"
    ]
  },
  "accelerations": {
    "constant": {
      "cardinal_velocity": {
        "y": -0.05
      }
    },
    "trig": {
      "sine": {
        "speed": {
          "x": 0.5,
          "y": 0,
          "z": 0
        },
        "amplitude": {
          "x": 1,
          "y": 0,
          "z": 0
        }
      },
      "cosine": {
        "speed": {
          "x": 0,
          "y": 0,
          "z": 0.5
        },
        "amplitude": {
          "x": 0,
          "y": 0,
          "z": 1
        }
      }
    }
  }
}
```
# Only Spawns In Deserts
```
{
  "type": "default",
  "particle_parameters": {
    "max_age": 100
  },
  "sprite": {
    "frames": [
      "biomeparticleweather:atexture"
    ]
  },
  "spawn_conditions": {
    "is_solid": true,
    "biome": {
      "is": [
        "minecraft:desert"
      ]
    }
  }
}
```

