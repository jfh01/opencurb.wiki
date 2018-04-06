A Timespan object indicates when a [[Regulation]], [[PaymentRequired]], [[PermitRequired]], or [[TimeLimit]] applies. It can be used to specify a variety of different types of time periods:

| Type | Description | Example(s) |
| :--- | :--- | :--- |
| *time of day* | A span of time during a day | `between 7am and 9:30am` |
| *day of week* | Specific days of the week | `Monday` or `Weekdays` |
| *day of month* | Specific days each month | `Last day of the month` or `odd numbered days` |
| *selected day of week* | Certain days of the week within each month | `1st and 3rd Friday of the month` or `odd-numbered Thursdays` |
| *fixed date ranges* | Specific date ranges | `August 2nd, 2018 through August 5th, 2018` |
| *annual date ranges* | Date ranges that apply every year | `April 1st through November 30th` |
| *designated periods* | Externally-defined named designations for time periods | `Holidays` or `Game Days` or `Snow Emergencies` |

Time periods can be combined to create a complex timespan. For example, a street cleaning No Parking rule that might apply between 10am and noon on the 2nd and 4th Thursday of each month between April 1st and November 30th.

| field name | format  | description | example | 
| :--- | :--- | :--- | :--- |
| effective_period | `object` | A specific range of dates that define a span of time or a range of dates that will occur every year | |
| effective_period.from | `string` (`MMDD` or `YYYYMMDD`) | The beginning date of a time period. This is either a full date or a month and day that will define the timespan on an annual basis | `20180802` or `0401` |
| effective_period.until | `string` (`MMDD` or `YYYYMMDD`) | The ending date of a time period. This is either a full date or a month and day that will define the timespan on an annual basis | `20180805` or `1130` | 
| days_of_week | `object` | Determines which days of the week will be included in a timespan. 
| days_of_week.days | `enum` (values: `Mo Tu We Th Fr Sa Su`) | List of days to include in the timespan | To specify weekdays: `["Mo", "Tu", "We", "Th", "Fr"]` |
| days_of_week.flags | `enum` (values: `1st 2nd 3rd 4th 5th last`) | Modifiers to indicate which days of the week during the month to include in the timespan | `["1st", "3rd"]` |
| days_of_month | `enum` (values: `1-31`, `last`, `odd`, `even`) | Specify specific days during the month to include in the timespan | To specify the 14th and last day of the month `["14", "last"] |
| time_of_day | `object` or `array` | Specific a time range during the day (or multiple time ranges) | |
| time_of_day.from | string (`HHMM`) | The beginning time (24H) of the time range | `0700` | 
| time_of_day.until | string (`HHMM`) | The ending time (24H) of the time range | `0930` | 


