# What is CurbSpec?
CurbSpec is a universal data standard for describing urban curb regulations. It exists to help government effectively manage and regulate the curb and to support public and private users of city streets.

# CurbSpec Design Principles 
1. ***Machine-readable:*** From navigation apps to connected cars, urban mobility is increasingly digital. CurbSpec allows computers to understand the curb, whether that's answering real-time questions like "where's the nearest place to drop off a passenger?" or modeling parking allocation scenarios for an entire neighborhood. 

1. ***Human-readable:*** People manage the curb, people use the curb, and so people must be able to work with CurbSpec without an giant learning curve. CurbSpec is written so that humans with basic technical training can read and write it. 

1. ***Reversible:*** Most curb management is not digitized today and this won't change overnight. To ease this transition, it must be possible to take existing signs and translate them into CurbSpec, and to use CurbSpec to generate a physical signage plan.

1. ***Adaptable:*** No two cities manage their curb in exactly the same way. CurbSpec is built as a universal standard that will support the many types of regulations and management practices in use today, and adapt to new models as they emerge.

1. ***Future-friendly:*** How we use the curb is changing. Parking is priced based on demand, new transportation services are operating in our cities, and one day vehicles without humans behind the wheel may deliver people and goods to the curb. CurbSpec exists to help make these futures a reality and will grow and adapt as urban mobility evolves.

# Data Model
| Object | Description |
| :--- | :--- | 
| ***[[Location]]*** | Identifies a particular section of curb to which regulations may apply |
| ***[[Regulation]]*** | Specifies a regulation that affects a [[Location]] |
| ***[[Timespan]]*** | Defines a span of time when a [[Regulation]] or other condition applies |
| ***[[User]]*** | Defines a type of curb user |
