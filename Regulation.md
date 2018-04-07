# General
A regulation defines a rule that applies to a particular [[Location]]. A given point on the curb may be subject to multiple regulations that apply at different [[times|Timespan]] or to different [[Users|User]]. It is possible to fully resolve all the applicable regulations at a given location to determine whether a given use scenario is allowed. It is also possible to programmatically identify locations with conflicting or ambiguous regulations.

Conceptually, regulations are defined by:

* _**what**:_ What rule applies 
* _**who**:_ To whom does the regulation apply
* _**when**:_ When does the regulation apply
* _**[[priority|Regulation priorities]]**:_ How should this regulation supersede or be superseded by others
* _**conditions** (optional):_ Other policies that impact the curb use

For any particular combination of _who_, _what_, _when_, and _priority_, there should be only a single applicable regulation at a given point on the curb.

# Definition
| field name | format  | description | example | 
| :--- | :--- | :--- | :--- |
| regulation_detail | `object` | Defines the _what_ of a regulation. Can be either prohibitive (e.g. "No Parking") or permissive ("Loading Zone") | |
| regulation_detail.type | `enum` | One of the [[regulation types]] | `No Parking` or `No Stopping` |
| regulation_detail.reason | `string` | An optional human-readable explanation that adds context to the regulation | `Street Cleaning` or `Construction Vehicles Only` |
| who | `object` | A [[User]] object that defines _who_ the regulation applies to. If not specified, regulation will be assumed to apply to all users. | |
| when | `object` | A [[Timespan]] object that determines _when_ the regulation applies ||
| priority | `int` (values: `1-4`) | Determines when this regulation should supersede or be superseded per the list of [[regulation priorities]] | |
| time_limit | `object`  | A [[TimeLimit]] object that defines the length of time the curb may be used under this regulation | | 
| payment | `object` | A [[Payment]] object that defines costs associated with the use of the curb | |