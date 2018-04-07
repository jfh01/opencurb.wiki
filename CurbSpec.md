# What is CurbSpec?
CurbSpec is a data standard for describing urban curb regulations. It exists to help government effectively manage and regulate the curb and to support public and private users of city streets.

# Design Principles 
1. ***Machine-readable:*** From navigation apps to connected cars, urban mobility is increasingly digital. CurbSpec allows computers to understand the curb, whether that's answering real-time questions like "where's the nearest place to drop off a passenger?" or modeling parking allocation scenarios for an entire neighborhood. 

1. ***Human-oriented:*** Curbs are managed and used by people, so CurbSpec must be useful to humans not just machines. CurbSpec is designed to be directly readable and writable by people with technical training, and to support tools that make it accessible to the non-technical. 

1. ***Reversible:*** Most curb management is not digitized today and this won't change overnight. To ease this transition, it must be possible to take existing signs and translate them into CurbSpec, and to use CurbSpec to generate a hypothetical physical signage plan.

1. ***Adaptable:*** No two cities manage their curb in exactly the same way. CurbSpec is built as a standard that will support the many types of regulations and management practices in use today, and adapt to new models as they emerge.

1. ***Future-friendly:*** How we use the curb is changing. Cities are adjusting parking prices based on demand, new transportation services are arriving on our streets, and vehicles without humans behind the wheel will one day deliver people and goods to the curb. CurbSpec exists to help make these futures a reality and will grow and adapt as urban mobility evolves.

# Data Model
| Object | Description |
| :--- | :--- | 
| ***[[Location]]*** | Identifies a particular section of curb to which [[Regulations | Regulation]] may apply |
| ***[[Regulation]]*** | A set of [[Rules|Rule]] that applies to a [[Location]] during a particular [[Timespan]]|
| ***[[Rule]]*** | A [[Regulation]] may have one or more [[Rules|Rule]] that define what particular curb users can and cannot do when a the [[Regulation]] is in effect | 
| ***[[Timespan]]*** | Defines a span of time when a [[Regulation]] or other condition applies |
| ***[[UserClass]]*** | Defines a category of road user for which a [[Rule]] may be applied. Can be used to denote permit holders, vehicle types, intended function, and more. |