This document will outline an extension of GAS which will enable easier and more flexible design patterns.

# GameplayTags

## Format

Each tag will be structured as 

`[Kind].[Feature].[TagName]`

The list of tag kinds will be 
* Ability
  * Identifies an GameplayAbility or set of abilities.
* Effect
  * Identifies a GameplayEffect or set of effects.
* Event
  * Identifies an event or pipeline.
* Input
  * Identifies an input action, not keys or buttons.
* Key
  * Used for maps/arrays/etc to identify objects, slots, etc.
* State
  * Represents a particular situation that an object or pipeline is in.
* Trait
  * Represents an option, behavior, or other kind of inherent descriptor

## Usage

When a set of tags is expected to be used in many places, then a custom subclass of `FGameplayTag` will be used. This class will be used to automatically filter tags to the correct parent tags, and auto-register any native tags.

Most tag fields should be left to be filled out in blueprints, but in cases where code needs to compare tags or a field needs a default tag, then native tags will be used. These should be declared in a `[Feature]Tags` file, and follow the naming format `NTag_[Feature]_[Description]`. Native tags should not match the tag name, but rather their usage. So for example, a native tag `State.Character.Dead` should not be named `NTag_State_Character_Dead` but rather `NTag_Character_Dead`. This allows tag names or usage to be changed without having to rename every use of the tag.

In blueprints, all tags should be set as properties on the class when possible. When it doesn't make sense to do so, a function library method to return a native tag is preferred.

# Attributes

WIP

Questions
* 3 big attribute sets or many smaller attribute sets
* attribute set subclassing? if yes, by character/ASC or by feature?
* 

## Sets

## Initialization

GameplayAttribute initialization usually comes down to setting the base value of an attribute after initialization. The basic pipeline will be to use a TMap or data table, then iterate through a list of Attribute-float pairs and set their base values. This will also allow for certain pipelines to change how they initialize attribute (such as affecting other attributes or changing the initialization value based on the current value).

It may be useful to create some custom meta specifiers which indicate which attributes need to be initialized on any given actor. Since `FGameplayAttribute` is essentially a wrapper for a `FProperty*` value, it should be reasonable to access the meta specifiers.

# GameplayEffects

## GE assets

The biggest question with gameplay effects is whether to use generic effects with lots of set-by-callers, or to use a new GE class for each specific use case. A hybrid solution might be an interesting approach here.

A base set of generic GameplayEffects like damage, damage over time, etc can be used to cover most use cases. However, each feature will be required to do this, and will not be a part of the ChimeraGAS plugin. Instead of direct referencing class, soft references in class properties should be used to allow easy substitution of custom GameplayEffects. 

For more complicated, mutable GameplayEFfects, the GameplayEffectContext will be the hero. Context tags, source/target tags, etc will be used to switch on certain pipelines, inform ModifierMagnitudeCalculations and GameplayEffectExecutionCalculations, etc.

GameplayEffects should be named `GE_[Feature]_[Name]`.

## Additional assets

Similar to GameplayEffects, a generic set of CustomApplicationRequirements and ModifierMagnitudeCalculations should prevent the proliferation of a billion different assets doing the same thing. Then specific assets can be created as needed.

Plugin CustomApplicationRequirements:
* 

Plugin ModifierMagnitdueCalculations:
* 

Any feature specific classes will go in their respective game feature.

# GameplayAbilities

##

## Ability Tasks

# Component

The first thing to note, is that many features and components will depend on an actor's ASC being ready. So a robust initialization system will be important. 

Spawn Actor -> Register Components 
                       -> Initialize ASC -> Initialize GAS Components

Either an interface, delegate, or both will be used to coordinate GAS components waiting for the ASC to initialize. 