Notes on tips and tricks demonstrated by Lyra.

# Animation

# Input

Custom input component inheriting from UEnhancedInputComponent.

EnhancedInput Stack:
* `FEnhancedActionKeyMapping` defines a mapping between a key/keys and `UInputAction`. This means it includes data like triggers, modifiers, etc. Also includes `FPlayerMappableKeyOptions` to dictate what name/mapping slot will dictate the binding.
* `UInputMappingContext` is a list of `FEnhancedActionKeyMapping`s.
* `UPlayerMappableInputConfig` is a PDA which holds a list of `UInputMappingContext`s along with priority.
* `UEnhancedInputComponent` handles binding input settings to code hooks through delegates.
* `UEnhancedPlayerInput` stores input mapping contexts, keybinds, enhanced action mappings, etc. Handles user input logic, and triggers bindings setup in the `UEnhancedInputComponent`.
* `UEnhancedInputLocalPlayerSubsystem`/`UEnhancedInputWorldSubsystem` implements `IEnhancedInputSubsystemInterface`, which is the main API for adding/removing/getting mapping contexts. Also allows access to `UEnhancedPlayerInput`.


Lyra Stack:
* `ULyraInputConfig` is a `UDataAsset` which contains mappings `UInputAction -> FGameplayTag`, which also forms a `FLyraInputAction`.
* `FMappableConfigPair` holds a soft `UPlayerMappleInputConfig` ref and settings on what to do when the feature is loaded/platform etc. `FLoadedMappableConfigPair` tracks platform, a loaded config, and an active flag.
* `ULyraSettingsLocal` is a `UGameUserSettings` which contains mappings `FName -> FKey` and `FLoadedMappableConfigPair` giving access to certain `UPlayerMappableInputConfig`.
* `ULyraInputComponent` is responsible for collecting and adding player input configs from local settings, which includes registering keybinds through the subsystem.
* GameFeatures add input configs to the local settings through a custom action. This adds an input mapping context to the `UEnhancedInputLocalPlayerSubsystem`.
* `ULyraPawnData` contains a `ULyraInputConfig` to apply.
* `ULyraHeroComponent` initializes player input by linking the `ULyraInputComponent` to the ASC, as well as look/move etc. 
* The ASC then handles pressed/released events based on the tag sent by the `ULyraInputComponent`.

# GameplayAbilities

They added GameFeatureActions for adding abilities/effects/etc.

## Input

Each `ULyraGameplayAbility` has a `ELyraAbilityActivationPolicy` (OnInputTriggered, WhileInputActive, OnSpawn). All abilities matching any pressed (or released) input tags will be sorted into InputPressed, InputHeld, and InputReleased arrays. Abilities are removed from InputHeld when the input is released. During `ALyraPlayerController::PostProcessInput`, the ASC will have `ProcessAbilityInput` called. The ASC will then attempt to activate any abilites which want to be activated by InputPressed or InputHeld. After that, any released inputs will trigger `AbilitySpecInputReleased` to be called on any appropriate specs, and then the InputPressed/InputReleased arrays will be cleared.