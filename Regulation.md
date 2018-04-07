# General
A regulation defines a rule that applies to a particular [[Location]]. A given point on the curb may be subject to multiple regulations that apply at different [[times|Timespan]] or to different [[Users|User]]. It is possible to fully resolve all the applicable regulations at a given location to determine whether a given use scenario is allowed. It is also possible to programmatically identify locations with conflicting or ambiguous regulations.

Conceptually, regulations are defined by:

* _**what**:_ What rule applies 
* _**who**:_ To whom does the regulation apply
* _**when**:_ When does the regulation apply
* _**[[priority|Regulation priorities]]**:_ How should this regulation supersede or be superseded by others
* _**conditions** (optional):_ Other policies that impact the curb use

For any particular combination of _who_, _what_, _when_, and _priority_, there should be only a single applicable regulation at a given point on the curb.

# Data Model
