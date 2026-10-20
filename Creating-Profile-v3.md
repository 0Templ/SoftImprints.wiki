# Creating a Profile (v3)

Create a resource pack that adds imprints to `minecraft:mud` using profile schema **v3**.

## 1. Resource pack structure

```text
MudImprintPack/
├── pack.mcmeta
└── assets/
    └── mud_imprints/
        ├── imprint_profiles/
        │   └── mud.json                      # profile definition
        ├── lang/
        │   └── en_us.json
        └── textures/
            ├── block/imprints/mud/
            │   ├── mud_base.png              # editor preview background
            │   └── sets/
            │       ├── standard_mud_layer_1.png
            │       ├── standard_mud_layer_2.png
            │       └── standard_mud_layer_3.png
            └── gui/sprites/icon/mud/
                └── mud_icon.png              # profile icon in the editor
```

`mud_imprints` is the namespace; `block` and `gui` are texture folders. The profile ID comes from its file path:

```text
assets/mud_imprints/imprint_profiles/mud.json
→ mud_imprints:mud
```

## 2. Fields at a glance

“For imprints” means the profile loads without this field but does not target any blocks.

| **Field** | **Required** | **Description** |
| --- | --- | --- |
| [Version](#3-version) - `version` | Yes, for v3 | Profile schema. |
| [Blocks](#4-blocks) - `supported_blocks` | For imprints | Target blocks. |
| [Priority](#5-priority) - `priority` | No | Profile selection order. |
| [Surface](#6-surface) - `surface` | No | Surface rendering. |
| [Resolution](#7-resolution) - `resolution` | No | Imprint grid size. |
| [Preview](#8-preview) - `preview` | No | Editor assets and sound. |
| [Decay](#9-decay) - `decay` | No | Imprint fading. |
| [Texture sets](#10-texture-sets) - `texture_sets` | Yes | Layer textures and variants. |
| [Layers](#11-layers) - `layers` | Yes | Layer shape and appearance. |

## 3. Version

Set `version` to `3` for this format. Omitting it selects legacy schema `1` and triggers migration.

```
"version": 3
```

## 4. Blocks

Use full block IDs in `supported_blocks`. If omitted, the list is empty and the profile targets no blocks.

```
"supported_blocks": ["minecraft:mud"]
```

Use regular blocks with a continuous top surface. Layered or unusual shapes need separate testing.

## 5. Priority

`priority` defaults to `100`. If profiles target the same block, the **higher priority** wins. You can also change it in the editor.

```
"priority": 110
```

## 6. Surface

Omitting `surface` uses these defaults:

```
"surface": {
  "mode": "repaint",
  "zero_layer_source": "surface"
}
```

### Mode

`surface.mode` accepts `"repaint"` to redraw the top surface with imprint layers, or `"overlay"` to draw imprints above the original surface.

### Zero-layer source

`surface.zero_layer_source` controls untouched cells in **repaint** mode: `"surface"` uses the block's original texture; `"profile"` uses `texture_sets.zero_layer`.

## 7. Resolution

Omitting `resolution` uses this default:

```
"resolution": {
  "map_size": 16
}
```

### Map size

`resolution.map_size` is the number of grid cells along each side of a block: `16` gives a 16 × 16 grid. This is separate from PNG resolution; start with 16 × 16 for both.

## 8. Preview

These optional fields are used by the editor.

```
"preview": {
  "base": "minecraft:block/mud",
  "icon": "mud_imprints:icon/mud/mud_icon",
  "landing_sound": "minecraft:block.mud.place"
}
```

### Base

`preview.base` fills the preview background. If omitted, it uses `texture_sets.zero_layer`.

```
"base": "mud_imprints:block/imprints/mud/mud_base"
```

This points to `assets/mud_imprints/textures/block/imprints/mud/mud_base.png`.

### Icon

`preview.icon` is the selectable profile card icon. Its ID is relative to `textures/gui/sprites/`:

```
"icon": "mud_imprints:icon/mud/mud_icon"
```

This points to `assets/mud_imprints/textures/gui/sprites/icon/mud/mud_icon.png`.

Set the icon explicitly: the fallback uses `texture_sets.zero_layer`, which usually refers to a block texture rather than a GUI sprite.

### Landing sound

`preview.landing_sound` plays when dropping a profile card in the priority editor.

```
"landing_sound": "minecraft:block.mud.place"
```

## 9. Decay

Omitting `decay` disables it for this profile. All child fields are optional.

```
"decay": {
  "enabled": true,
  "grace_seconds": 30,
  "ramp_seconds": 25,
  "chance": 0.04,
  "depth_bias": 0.5
}
```

### Enabled

`decay.enabled` defaults to `false`. Set it to `true` to allow fading for this profile; the global **Trail decay** setting must also be enabled.

### Grace period

`decay.grace_seconds` is the delay after the last imprint on a block before fading begins.

### Ramp duration

`decay.ramp_seconds` is the time over which fading builds up to full strength after the grace period.

### Chance

`decay.chance` is the base probability used for a decay step. Higher values generally fade imprints faster.

### Depth bias

`decay.depth_bias` makes deeper imprint cells more resistant to fading as the value increases.

## 10. Texture sets

All three child fields are required. This short example uses one layer:

```
"texture_sets": {
  "selected": "standard",
  "zero_layer": "minecraft:block/mud",
  "textures_by_value": {
    "standard": {
      "1": "mud_imprints:block/imprints/mud/sets/standard_mud_layer_1"
    }
  }
}
```

Create the PNGs shown in the folder tree. Block texture IDs omit `textures/` and `.png`:

```text
mud_imprints:block/imprints/mud/sets/standard_mud_layer_1
```

This points to:

```
assets/mud_imprints/textures/block/imprints/mud/sets/standard_mud_layer_1.png
```

### Selected set

`texture_sets.selected` is required and must match a set name in `textures_by_value`, such as `"standard"`. The editor can switch between sets.

### Zero layer

`texture_sets.zero_layer` is required even with `zero_layer_source: "surface"`. It supplies the texture for untouched cells when the source is `"profile"` and serves as the fallback for preview assets.

### Textures by value

`texture_sets.textures_by_value` is required. Each named entry is a texture set; its numbered keys match the layers' `value` fields. Add another set beside `standard` to offer another appearance.

## 11. Layers

Include at least one enabled layer with a positive value and a matching texture. Layers are applied in increasing `value` order. The fields below belong to each object in the array.

```
"layers": [
  {
    "value": 1,
    "enable": true,
    "expand": 1,
    "inner_jitter": 0.0,
    "outer_jitter": 0.0,
    "erosion": 0.0
  }
]
```

### Value

Give each layer a unique `value` from `1` to `127`, with a matching texture key in each set. Specify it explicitly; omission produces `0`.

### Enable

`enable` defaults to `false`. Set it to `true` for active layers.

### Expand

`expand` sets how many grid cells the layer extends outward.

### Inner jitter

`inner_jitter` adds scattered cells along the layer's inner edge.

### Outer jitter

`outer_jitter` adds scattered cells just outside the layer's outer edge.

### Erosion

`erosion` removes cells near exposed edges to break up the layer's shape.

## 12. UI display names

Add display names to `assets/mud_imprints/lang/en_us.json`:

```
{
  "imprint_profile.mud_imprints.mud": "Mud",
  "imprint_profile.mud_imprints.mud.standard": "Standard"
}
```

These name the profile and its texture set.

## 13. Complete mud profile

Put this in `assets/mud_imprints/imprint_profiles/mud.json`:

```
{
  "version": 3,
  "priority": 110,
  "supported_blocks": [
    "minecraft:mud"
  ],
  "surface": {
    "mode": "repaint",
    "zero_layer_source": "surface"
  },
  "resolution": {
    "map_size": 16
  },
  "preview": {
    "base": "mud_imprints:block/imprints/mud/mud_base",
    "icon": "mud_imprints:icon/mud/mud_icon",
    "landing_sound": "minecraft:block.mud.place"
  },
  "decay": {
    "enabled": true,
    "grace_seconds": 30,
    "ramp_seconds": 30,
    "chance": 0.04,
    "depth_bias": 0.5
  },
  "texture_sets": {
    "selected": "standard",
    "zero_layer": "minecraft:block/mud",
    "textures_by_value": {
      "standard": {
        "1": "mud_imprints:block/imprints/mud/sets/standard_mud_layer_1",
        "2": "mud_imprints:block/imprints/mud/sets/standard_mud_layer_2",
        "3": "mud_imprints:block/imprints/mud/sets/standard_mud_layer_3"
      }
    }
  },
  "layers": [
    {
      "value": 1,
      "enable": true,
      "expand": 0,
      "inner_jitter": 0.22,
      "outer_jitter": 0.1,
      "erosion": 0.17
    },
    {
      "value": 2,
      "enable": true,
      "expand": 1,
      "inner_jitter": 0.4,
      "outer_jitter": 0.1,
      "erosion": 0.05
    },
    {
      "value": 3,
      "enable": true,
      "expand": 1,
      "inner_jitter": 0.3,
      "outer_jitter": 0.2,
      "erosion": 0.1
    }
  ]
}
```

