## Simulator Overview
The simulator starts by creating the processes necessary for it to run. The user inputs their desired seed value and then the distribution of values are set. A loop generates 40 processes with random service times and random memory requirements. Our total memory requirements is limited to 10000 KB by subtracting the value of the previous processes memory requirements from the distribution of possible memory requirements that can be generated. By doing so all the processes memory requirements will add up to 10000 KB.

## Major Data Storage Components
We created three structs to store the processes at different points in the simulator. Our first structure is a process node that contains the service time, memory, and ID of a process. Service times and memory requirements are created randomly, and the processes are stored in a queue. 

Our algorithm is implemented with a doubly linked list, and we represented both empty and filled memory blocks as structs. The freeBlock and allocatedBlock structures hold the dynamic size of the block, its position in memory, and the blockID so the linked list can be easily searched.

## Functionality
pieces of functionality

## Code Organization

## UML Diagram

## Data Flow Diagram