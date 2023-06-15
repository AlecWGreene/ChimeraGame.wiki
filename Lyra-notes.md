Notes on tips and tricks demonstrated by Lyra.

# Input

Custom input component inheriting from UEnhancedInputComponent.

* ULyraInputConfig is a DataAsset which contains mappings UInputAction -> FGameplayTag
* UEnhancedInputLocalPlayerSubsystem/UEnhancedInputWorldSubsystem implements IEnhancedInputSubsystemInterface, which is the main API for adding/removing/getting mapping contexts.
* ULyraInputComponent is responsible for collecting and adding player input configs from local settings
* GameFeatures add input configs to the local settings through a custom action.

# GameplayAbilities

They added GameFeatureActions for adding abilities/effects/etc.