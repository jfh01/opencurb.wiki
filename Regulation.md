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
| rules | `array` | An array of [[Rule]] objects that d
| priority | `int` (values: `1-4`) | Determines when this regulation should supersede or be superseded per the list of [[regulation priorities]] | |

# Examples
| | |
| :---- | :---- |
| [[Examples of Simple Regulations]] | Simple, common regulatory scenarios typically involving one or two basic rules  |
| [[Examples of Complex Regulations]] | Complex scenarios that address multiple user classes and more complicated expressions of time |
| [[Examples of Extreme Regulations]] | Don't try this at home |
| [[Examples of Future Regulation]] | New or emerging regulatory scenarios that can be enabled by CurbSpec | 

## Basic Regulations

### No Stopping 

No Stopping is allowed by anyone at any time.

**Sign**

<img src="http://cdn.shopify.com/s/files/1/0544/7277/products/IMG_8490_5ed7374d-11f9-4667-8fbd-480f9e74bbfb_grande.JPG?v=1520789932" width="200">

**CurbSpec**
```
{
  rules: [
    { 
      rule: "No Stopping"
    },
  priority: 4
}
```


### Unrestricted parking w/ snow emergency
This regulation defines a No Parking rule during snow emergencies.

**Sign**

<img src="https://thumb1.shutterstock.com/display_pic_with_logo/60395/60395,1161046392,3/stock-photo-emergency-snow-route-sign-washington-dc-2008808.jpg" width="200">

**CurbSpec**
 
```
{ 
  rules: [ 
    {
      rule: "No Parking",
    }
  ]
  priority: 2,
  when: {
    designated_period: {
      name: "Snow Emergency",
      apply: "only_during"
    }
  }
}
```

### Resident parking
This regulation applies on Monday through Saturday, except holidays. The first rule allows parking by permit holders. The second rule disallows parking by everyone else. 

**Sign**

<img src="http://www.boston.com/yourtown/news/assets_c/2010/11/calebneelon01-thumb-200x274-26462.jpg" width="200">

**CurbSpec**
 
```
{
  when: {
    days_of_week: {
      days: ["Mo", "Tu", "We", "Th", "Fr", "Sa"]
    },
    designated_period: {
      name: "Holidays",
      apply: "except_during"
    } 
  },
  rules: [
    { // this rule applies to people with permits
      rule: "Parking",
      who: {
        class: "Resident Permit"
      }
    },
    { // this rule applies to everyone else
      rule: "No Parking"
    }
  ],
  priority: 4
}
```

### Limited time parking
Parking is limited to one hour between 8am and 7pm Monday through Saturday.

**Sign**

<img src="https://cdn.xl.thumbs.canstockphoto.com/parking-sign-stock-images_csp18369758.jpg" width="200">

**CurbSpec**
 
```
{  
  rule: "Parking",
  priority: 4,
  time_limit: {
    minutes: 60,
    when: {
      days_of_week: {
        days: ["Mo", "Tu", "We", "Th", "Fr", "Sa"]
      },
      time_of_day: {
        from: "0800",
        until: "1900"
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
  when: { 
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