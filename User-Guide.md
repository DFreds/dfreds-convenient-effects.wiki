## Dependency Modules

### SocketLib

SocketLib allows convenient effects to be executed as if they were applied by a GM, even if a player is the one that triggers them.

#### Why have this dependency?

If you allow your players to view the convenient effects app via the settings and they set their personal settings to Prioritize Targets, they can now actually apply effects to any linked or PC actors they're targeting.

This also fixes the integration with Midi QoL (see section) so that any matching effects can be applied to linked tokens such as named NPCs or other player characters when they target them and cast spells/use features.

SocketLib only affects the above use cases. If you were using and enjoying Convenient Effects without letting (pesky) players use it and without the Midi integration, nothing else changes for you.

### LibWrapper

LibWrapper allows for wrapping core Foundry functions.

#### Why have this dependency?

LibWrapper provides an easy way to wrap Foundry methods while minimizing the chances of two modules conflicting with each other. While this is not _technically_ a hard dependency, you will get a popup explaining that a fallback is being used (included with this module). You should enable libWrapper to remove this popup.

## Helpful Modules

## Basic Usage

## Adding and Removing Status Effects

This module allows any of the defined effects (custom or included) to be added as status effects on the token. To do so, first enable the [Modify Status Effects](https://github.com/DFreds/dfreds-convenient-effects/wiki/User-Guide#Modify-Status-Effects) so that the setting is set to either Replace or Add.

Once enabled, simply right click on any effect in the Convenient Effects application and select Toggle Status Effect to add or remove the effect from the list. This will apply or remove an icon next to the effect to indicate the state of the status effect. Once you are finished, everyone connected to the game should reload the Foundry application to see the changes.

Note: Convenient Effects ships with all the standard [conditions](https://roll20.net/compendium/dnd5e/Conditions#content) automatically set to be status effects. Any or all of these can be removed or disabled. If you ever want to set the status effects back to the defaults, click the "Reset Status Effects to Defaults" button located at the top of the app. 

**Conflict**: You should not use this and Combat Utility Belt's "Enhanced Conditions" at the same time, as multiple modules replacing/adding to the available status effects can cause conflicts.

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