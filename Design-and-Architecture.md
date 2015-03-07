Summary:

- **Pluggable Architecture:** You can make plugins. Like 2d (gravity-based) maps.
- **Moddable and Data Driven:** You can change stats of items, monsters, etc. by editing data (text) files. You can replace sounds and images as you like. You can create new content.
- **Cross-Platform:** Runs on Windows and Linux (desktop), and OUYA (if there's time).

# Platform

If plugin architecture is out, why not do it in Flash? We can sell the Android/OUYA version (or maybe the desktop version) for a nominal price (eg. $1).

# Revisit Customization

Without knowing what use-case we cater to, we don't know what we're doing here. There are lots of decisions to be made:

- Do we settle for data-driven only, and push all events, etc. into data files?
- If we allow code, do we do plugins via compiled code, or hxscript?
- If it's all data-driven, do we provide scripts for existing monsters, characters, etc. to modify?
- Is it possible to create a Total Conversion? If so, are we just making ActionRpgMaker?


If we use an entity-component system, entities are just components. We can define entities as components, using constructors, eg:

```
Slime {
  Sprite: slime.png
  Health: 40
  Stats: { Strength: 20, Agility: 7 }
}
```

Using some cleverness, we know `Sprite` means `Create a SpriteComponent`. Can we extend this, allowing users to create, compile, and drop their own components in, and reference them, passing in the values to the constructor?

# Mods: Custom Assets

We use a probing method for assets. If your plugin name is `blah` and you want to load `slime.png` we:

- Look in `assets/blah/slime.png`, and if not found:
- Look in `assets/slime.png` (our provided, built-in one)