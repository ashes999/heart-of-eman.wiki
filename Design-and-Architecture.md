Summary:

- **Pluggable Architecture:** You can make plugins. Like 2d (gravity-based) maps.
- **Moddable and Data Driven:** You can change stats of items, monsters, etc. by editing data (text) files. You can replace sounds and images as you like. You can create new content.
- **Cross-Platform:** Runs on Windows and Linux (desktop), and OUYA (if there's time).

**Note:** revisit this. Customization is easiest if it's **data only** (files, data, but not code). We have to re-visit what we provide to the user (as an API) and what kind of mods we want to allow -- eg. total conversions

# Mods: Custom Assets

We use a probing method for assets. If your plugin name is `blah` and you want to load `slime.png` we:

- Look in `assets/blah/slime.png`, and if not found:
- Look in `assets/slime.png` (our provided, built-in one)