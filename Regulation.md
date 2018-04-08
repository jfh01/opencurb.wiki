# General
A regulation defines [[Rules|Rule]] that are applied to a span of curb during a particular [[TimeSpan]]. A given regulation has one more [[Rules|Rule]] which may apply to different road users ([[UserClasses|UserClass]]).

It is possible to fully resolve all the applicable regulations at a given location to determine whether a given use scenario is allowed by a particular user at a particular time. It is also possible to programmatically identify locations with conflicting or ambiguous regulations.

Conceptually a regulation has two parts:

* _**when**:_ When does the regulation apply?
* _**rules**:_ One or more rules that may up the regulation
* _**[[priority|Regulation priorities]]**:_ How should this regulation supersede or be superseded by others

Rules have three parts:

* _**who**:_ To whom does the regulation apply
* _**what**:_ What rule applies 
* _**conditions** (optional):_ Other policies that impact the curb use

For any particular combination of _who_, _what_, _when_, and _priority_, there should be only a single applicable regulation at a given point on the curb.

# Definition
| field name | format  | description | example | 
| :--- | :--- | :--- | :--- |
| when | `object` | A [[Timespan]] object that determines _when_ the regulation applies ||
| rules | `Rule object` or `array of Rule objects` | One or more [[Rule]] objects that may apply when the regulation is in effect |
| priority | `int` (values: `1-4`) | Determines when this regulation should supersede or be superseded per the list of [[regulation priorities]] | |

# Examples
| | |
| :---- | :---- |
| [[Examples of Simple Regulations]] | Simple, common regulatory scenarios typically involving one or two basic rules  |
| [[Examples of Complex Regulations]] | Complex scenarios that address multiple user classes and more complicated expressions of time |
| [[Examples of Extreme Regulations]] | Don't try this at home |
| [[Examples of Future Regulation]] | New or emerging regulatory scenarios that can be enabled by CurbSpec | 

