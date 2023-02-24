# Usage

Convenient Effects adds some functions that developers can utilize.

## API

The entirety of the API is located and documented in this file: https://github.com/DFreds/dfreds-convenient-effects/blob/main/scripts/effect-interface.js.

It can be accessed via `game.dfreds.effectInterface`.

## Hooks

Convenient Effects currently provides the following hooks:

- 'dfreds-convenient-effects.ready' - Called when Convenient Effects is done initializing everything

## Data Flags

Convenient Effects utilizes some of its own flags on `ActiveEffect` objects. These can be useful to know if creating your own effects with the API. They are all located at `activeEffect.flags['dfreds-convenient-effects']?.['{flagName}']` or via `activeEffect.getFlag('dfreds-convenient-effects', '{flagName}')`.

- `description` - string - The description of the effect
- `isConvenient` - boolean - Indicator for certain hooks to ensure that the effect in question is convenient
- `isDynamic` - boolean - Indicator that some data on the effect will dynamically change. This shouldn't really be used by another dev as it applies to specific effects and is handled internally.
- `isViewable` - boolean - Indicator that determines if the effect should be shown in the app
- `nestedEffects` - string[] - List of nested effect labels that will be used to prompt the user for an answer. Note that these effect labels should correspond to effects that already exist.
- `subEffects` - object[] - List of active effect objects that are applied as sub-effects.