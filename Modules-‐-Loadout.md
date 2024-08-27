This set of modules' goal is to have a quick and easy system of being able to change units' loadouts depending on their role.

# Loadout: Apply to Group

This module must be placed on a unit.

The purpose of this module is to apply a preset of loadouts to a group of units based on each unit's role.

# Loadout: Apply to Single Unit

This module must be placed on a unit.

The purpose of this module is to apply a preset of loadouts to a single unit, either based a special loadout defined for single units or, if the prior isn't defined, based on its role.

# Loadout: Presets

This module can be placed anywhere.

The purpose of this module is to create, delete, import, export and select loadout presets which can be applied to units.

- **Create new loadout preset:** Where you type the name for a new preset. If a preset with the same name exists already, it will not overwrite the existing preset and exit without saving. If left blank, no new preset is created.
- **Select loadout preset:** This drop-down menu allows you to select which preset you are interacting with.
- **Import new loadout preset:** This edit box allows you to import a whole preset's data (name not included) from some an external source.
- **Export current preset:** If you want to export the current data and give it to someone else, select this option.

# Loadout: Set

# How to use the loadout modules

## Creating/Importing a preset

1. Place down the `Loadout: Presets` module and place it down.
2. Select either an existing preset or create a new one by typing a name into the `Create new loadout preset` edit box.
3. If you have gotten data from someone/somewhere else and want to import it, paste said data in `Import new loadout preset`. If you creating a new preset, it will select the new preset over what you currently have selected in `Select loadout preset`.
4. Press `Ok` to save and select the preset. It will display a message at the top saying which preset you've selected.

## Editing a preset's data

1. Place down the `Loadout: Presets` module and place it down.
2. Select an existing preset in `Select loadout preset` and press `Ok`. It will display a message at the top saying which preset you've selected.
3. Place down the `Loadout: Set` module and place it down. It will display a message at the top saying which preset you've selected.
4. Edit data by completely removing the existing data and pasting new data in its place.
5. Press `Ok` to save.