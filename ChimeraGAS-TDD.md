This document will outline an extension of GAS which will enable easier and more flexible design patterns.

# GameplayTags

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

When a set of tags is expected to be used in many places, then a custom subclass of `FGameplayTag` will be used. This class will be used to automatically filter tags to the correct parent tags, and auto-register any native tags.

Most tag fields should be left to be filled out in blueprints, but in cases where code needs to compare tags or a field needs a default tag, then native tags will be used. These should be declared in a `[Feature]Tags` file, and follow the naming format `NTag_[Feature]_[Description]`. Native tags should not match the tag name, but rather their usage. So for example, a native tag `State.Character.Dead` should not be named `NTag_State_Character_Dead` but rather `NTag_Character_Dead`. This allows tag names or usage to be changed without having to rename every use of the tag.

# Attributes

WIP

Questions
* 3 big attribute sets or many smaller attribute sets
* attribute set subclassing? if yes, by character/ASC or by feature?
* 

# GameplayEffects



# GameplayAbilities
