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
| rule | `string` | The primary rule that this regulation is applying. Should be broadly defined and not include details about time or user-specific restrictions. | `Parking` or `No Stopping` or `Taxi Stand` |
| reason | `string` | An optional human-readable explanation that adds context to the rule | `Street Cleaning` or `Construction Zone` |
| who | `object` | A [[User]] object that defines _who_ the regulation applies to. If not specified, regulation will be assumed to apply to all users. | |
| when | `object` | A [[Timespan]] object that determines _when_ the regulation applies ||
| priority | `int` (values: `1-4`) | Determines when this regulation should supersede or be superseded per the list of [[regulation priorities]] | |
| time_limit | `object`  | A [[TimeLimit]] object that defines the length of time the curb may be used under this regulation | | 
| payment | `object` | A [[Payment]] object that defines costs associated with the use of the curb | |

# Examples
### Unrestricted parking
Defines an unrestricted parking zone with provision for snow emergencies
```
{  
  rule: "Parking",
  priority: 4
}
{ 
  rule: "No Parking - Tow Zone",
  priority: 2,
  when: [TimeSpan] {
    designated_period: {
      name: "Snow Emergency",
      apply: "only_during"
    }
}

```

### Time limited parking during certain hours
Parking is allowed at all times, but limited to one hour between 9am and 6pm Monday through Friday.
```
{  
  rule: "Parking",
  priority: 4,
  time_limit: {
    minutes: 120,
    when: [TimeSpan] {
      days_of_week: {
        days: ["Mo", "Tu", "We", "Th", "Fr"]
      },
      time_of_day: {
        from: "0900",
        until: "1800"
      }
    }
  }
}
```

### Mixed no stopping, loading zone, parking
No parking is allowed during rush hour (7am - 9:30am and 4pm - 6:30pm, Monday through Friday). During the day on weekdays, the location can be used as a commercial loading zone with a 30 minute time limit. Overnight and on weekends the location can be used as general parking. 
```
{  
  rule: "No Stopping - Tow Zone",
  priority: 3,
  when: { [TimeSpan]
    days_of_week: {
      days: ["Mo", "Tu", "We", "Th", "Fr"]
    },
    time_of_day: [
      {from: "0700", until: "0930"},
      {from: "1600", until: "1830}
    ]
  }
}
{
  rule: "Commercial Loading Zone",
  priority: 4,
  when: { [TimeSpan]
    days_of_week: { 
      days: ["Mo", "Tu", "We", "Th", "Fr"]
    },
    time_of_day: {
      from: "0930", until: "1600"}
    }
  },
  time_limit: { [TimeLimit]
    minutes: 30
  }
}
{
  rule: "Parking",
  priority: 4,
  when: { [TimeSpan]
    days_of_week: {
      days: ["Mo", "Tu", "We", "Th", "Fr"]
    },
    time_of_day: [
      {from: "0000", until: "0700"},
      {from: "1600", until: "0000"}
    ]
  }
}
{
  rule: "Parking",
  priority: 4,
  when: { [TimeSpan]
    days_of_week: {
      days: ["Sa", "Su"]
    }
  }
}
```