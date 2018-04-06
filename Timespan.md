A Timespan object indicates when a [[Regulation]], [[PaymentRequired]], [[PermitRequired]], or [[TimeLimit]] applies. It can be used to specify a variety of different types of time periods:

| Type | Description | Example(s) |
| :--- | :--- | :--- |
| *time of day* | A span of time during a day | `between 7am and 10am` |
| *day of week* | Specific days of the week | `Monday` or `Weekdays` |
| *selected day of week* | Certain days of the week within each month | `1st and 3rd Friday of the month` or `odd-numbered Thursdays` |
| *fixed date ranges* | Specific date ranges | `August 2nd, 2018 through August 5th, 2018` |
| *annual date ranges* | Date ranges that apply every year | `April 1st through November 30th` |
| *designated periods* | Arbitrary named designations, defined in other regulations | `Holidays` or `Game Days` or `Snow Emergencies` |

Time periods can be combined to create a complex timespan. For example `Between 10am and noon on the 2nd and 4th Thursday of each month.`
