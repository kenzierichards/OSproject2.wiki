<A page that provides a detailed explanation of your overall simulator and how it works. Make sure you
discuss major data storage components, pieces of functionality, and code organization. Please do not
just post large screenshots of your code. Diagrams of your program, such as UML diagrams or data flow
diagrams, are strongly encouraged, though they still need to be described in the report.>

## Simulator Overview
The simulator starts by creating the processes necessary for it to run. The user inputs their desired seed value and then the distribution of values are set. A loop generates 40 processes with random service times and random memory requirements. Our total memory requirements is limited to 10000 KB by subtracting the value of the previous processes memory requirements from the distribution of possible memory requirements that can be generated. By doing so all the processes memory requirements will add up to 10000 KB.

## Major Data Storage Components
Will use structs to simulate storing a process

## Functionality

## Code Organization

## UML Diagram

## Data Flow Diagram