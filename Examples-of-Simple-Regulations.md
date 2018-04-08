# No Stopping 

No Stopping is allowed by anyone at any time.

### **Sign**

<img src="http://cdn.shopify.com/s/files/1/0544/7277/products/IMG_8490_5ed7374d-11f9-4667-8fbd-480f9e74bbfb_grande.JPG?v=1520789932" width="200">

### **CurbSpec**
```
{
  rules: [
    { 
      rule: "No Stopping"
    },
  priority: 4
}
```


# Unrestricted parking w/ snow emergency
This regulation defines a No Parking rule during snow emergencies.

### **Sign**

<img src="https://thumb1.shutterstock.com/display_pic_with_logo/60395/60395,1161046392,3/stock-photo-emergency-snow-route-sign-washington-dc-2008808.jpg" width="200">

### **CurbSpec**
 
```
{ 
  rules: [ 
    {
      rule: "No Parking",
      reason: "Snow Emergency Route"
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

# Resident parking
This regulation applies on Monday through Saturday, except holidays. The first rule allows parking by permit holders. The second rule disallows parking by everyone else. 

### **Sign**

<img src="http://www.boston.com/yourtown/news/assets_c/2010/11/calebneelon01-thumb-200x274-26462.jpg" width="200">

### **CurbSpec**
 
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

# Limited time parking
Parking is limited to one hour between 8am and 7pm Monday through Saturday.

### **Sign**

<img src="https://cdn.xl.thumbs.canstockphoto.com/parking-sign-stock-images_csp18369758.jpg" width="200">

### **CurbSpec**
 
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