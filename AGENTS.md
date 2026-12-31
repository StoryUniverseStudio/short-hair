# Short hair: notes for AI agents

A head of short hair for Blender, strand by strand. Its length, volume, hairline and comb direction can be changed, and it fits any head shape. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Short hair.blend` | The node group `Short hair` |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder. `human-body` has to be beside it.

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

group, model = load("../human-body/Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
body = bpy.data.objects.new("Body", model.data); bpy.context.scene.collection.objects.link(body)
put(body, group, Bust_only=True)

group, = load("Short hair.blend", ("node_groups", "Short hair"))
obj = bpy.data.objects.new("Short hair", bpy.data.hair_curves.new("Short hair")); bpy.context.scene.collection.objects.link(obj)
put(obj, group, Body=body, Length_on_top=0.06, Comb_direction=3.1)
```

## What to rely on

- **It needs a hair curves object.** Blender doesn't draw strands that nodes make on a mesh.
- **The same hairs stay in place** whatever the face does, so nothing flickers. Only the number of hairs, the hairline, Seed and Detail change which hairs there are.
- **Material:** `Hair`. [Hair](https://github.com/StoryUniverseStudio/hair) is made for it.
- **On a Mac,** turn off MetalRT in the Cycles settings for close-ups. It can draw dots at the tips of hairs.

## Change it

The script is `short-hair/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them.
