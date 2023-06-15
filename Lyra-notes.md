Notes on tips and tricks demonstrated by Lyra.

# Input

Custom input component inheriting from UEnhancedInputComponent.

EnhancedInput Stack:
* `ULyraInputConfig` is a `UDataAsset` which contains mappings `UInputAction -> FGameplayTag`
* `FEnhancedActionKeyMapping` defines a mapping between a key/keys and `UInputAction`. This means it includes data like triggers, modifiers, etc. Also includes `FPlayerMappableKeyOptions` to dictate what name/mapping slot will dictate the binding.
* `UInputMappingContext` is a list of `FEnhancedActionKeyMapping`s.
* `UPlayerMappableInputConfig` is a PDA which holds a list of `UInputMappingContext`s along with priority.
* `FMappableConfigPair` holds a soft `UPlayerMappleInputConfig` ref and settings on what to do when the feature is loaded/platform etc. `FLoadedMappableConfigPair` tracks platform, a loaded config, and an active flag.
* `UEnhancedInputComponent` handles binding input settings to code hooks through delegates.
* `UEnhancedPlayerInput` stores input mapping contexts, keybinds, enhanced action mappings, etc. Handles user input logic, and triggers bindings setup in the `UEnhancedInputComponent`.

Lyra Stack:
* UEnhancedInputLocalPlayerSubsystem/UEnhancedInputWorldSubsystem implements IEnhancedInputSubsystemInterface, which is the main API for adding/removing/getting mapping contexts.
* ULyraInputComponent is responsible for collecting and adding player input configs from local settings, which includes registering keybinds through the subsystem.
* GameFeatures add input configs to the local settings through a custom action.

# GameplayAbilities

They added GameFeatureActions for adding abilities/effects/etc.