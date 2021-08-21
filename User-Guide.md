Table of Contents:

- [Module Configuration](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Module-Configuration)
  - [Chat Message Permission](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Chat-Message-Permission)
  - [Controls Permission](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Controls-Permission)
  - [Integrate with ATL](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Integrate-with-ATL)
  - [Integrate with Token Magic](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Integrate-with-Token-Magic)
  - [Modify Status Effects](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Modify-Status-Effects)
  - [Prioritize Targets](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Prioritize-Targets)

## Dependency Modules

## Helpful Modules

## Adding and Removing Status Effects

## Creating Custom Effects

## Using Macros

## Integrating with Midi-QoL

## Module Configuration

![Settings](https://github.com/DFreds/dfreds-convenient-effects/blob/main/docs/settings.png)

### Chat Message Permission

Whenever a convenient effect is applied, removed, or expires from a time limit, you have the option to print out the information in chat. This setting dictates who the chat message is sent to by their role. All roles with privilege equal to or higher than the selected role are sent the message.

Chat messages can be disabled for everyone by setting the selection to 'None'.

### Controls Permission

Two new control buttons are added to the token controls on the left. This setting dictates which roles should be able to access these new controls. All roles with privilege equal to or higher than the selected role are able to view and use the controls.

The controls can be disabled for everyone by setting the selection to 'None'.

### Integrate with ATL

Certain convenient effects have built-in integration with [ATL](https://foundryvtt.com/packages/ATL) to change the amount of light the token emits via an active effect. Examples include Torch, the Light cantrip, and Holy Aura. If this setting is enabled, it allows these effects to be added.

### Integrate with Token Magic

Certain convenient effects have built-in integration with [Token Magic](https://foundryvtt.com/packages/tokenmagic/) to apply token effects via an active effect. Examples include Blur, Mirror Image, and Shield. If this setting is enabled, it allows these effects to be added.

Note that this also requires [DAE](https://foundryvtt.com/packages/dae/) to work.

### Modify Status Effects

The status effects that are shown when right-clicking a token can be modified by this module. If you set this to option to Replace, all default status effects provided by Foundry will be overwritten by the status effects from this module. If you set this option to Add, the status effects from this module are appended to the end of the Foundry default status effects.

Note that this requires a full reload of Foundry on change (done automatically). Also note that using this feature is incompatible with [Combat Utility Belt](https://foundryvtt.com/packages/combat-utility-belt).

### Prioritize Targets

If enabled, this setting prioritizes applying convenient effects to targets before selected tokens. While not totally useful for a GM who can select any token on the canvas, this is particularly useful for players that have access to the new token controls (see [Controls Permission](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Controls-Permission)).