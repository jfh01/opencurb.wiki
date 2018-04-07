# General
A TimeLimit is typically used to define the amount of time a user is allowed to occupy the curb for its regulated purpose. A limit may only apply during certain periods.

# Definition

# Definition
| field name | format  | description | example | 
| :--- | :--- | :--- | :--- |
| minutes | `int` | The amount of time (in minutes) that a user is allowed to stay at the location  | `120` |
| applies | `object` | An optional [[TimeSpan]] object that determines when the limit applies | |

# Examples

### Simple limit
Defines a 30 minute time limit.
```
{
  minutes: 30
}
```

### Complex limit
Defines a two hour time limit between 9am and 6pm Monday through Friday. The limit would not apply at other times.
```
{
  minutes: 120,
  applies: [TimeSpan] {
    days_of_week: {
      days: ["Mo", "Tu", "We", "Th", "Fr"]
    },
    time_of_day: {
      from: "0900",
      until: "1800"
    }
  }
}