# Mouth tissue: notes for AI agents

Enamel, gums and tongue for Blender and Cycles. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Mouth tissue.blend` | The materials |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

material, = load("Mouth tissue.blend", ("materials", "Enamel"))
bpy.ops.mesh.primitive_uv_sphere_add(radius=0.012); obj = bpy.context.object
obj.data.materials.append(material)
obj["Whiteness"] = 0.5
```

## What to rely on

- **Enamel** reads the object property `Whiteness` and the attribute `tip`, which makes the biting edge clearer.
- **Gum and Tongue** have no settings.

## Change it

The script is `mouth-tissue/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them.
