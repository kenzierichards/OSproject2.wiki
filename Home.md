## Project Summary
For this project, we will be implementing the first-fit memory management strategy to see how the algorithm functions across various scenarios constraining system memory. Our program will simulate 40 randomly generated processes using a seed value with different service and memory requirements that collectively total to 10 MB, and load them into memory every 100 cycles for each scenario. These processes will be loaded onto one of 4 simulated processors running at 3GHz

The first memory management scenario we will be implementing uses malloc() and free() functions to allocate memory. The second scenario requires designing the first-fit memory management algorithm with its own malloc and free functions to allocate memory. The third scenario constrains the system memory to 5 MB and requires processes that are cannot be loaded onto memory be placed on a queue until memory space is freed. Additionally, processes that exceed the total system memory will be rejected. The last scenario constrains system memory to 1 MB with the same requirements.

Some data points that we will keep track of are
* The amount of time in nanoseconds it took for that scenario to complete
* The list of processes in the order they were processes, and for each process
     1. ID number
     1. Service time
     1. Memory Requirements
     1. Scenario 2, 3 & 4 - Where in simulated memory the process was stored during execution. If process not able to be allocated, this will be noted

Each scenario should also be completed in a reasonable amount of time, running no more than 10 minutes

## Pages
[Memory Management Strategy](https://github.com/kenzierichards/OSproject2/wiki/Memory-Management-Strategy)  
[Simulator Explanation](https://github.com/kenzierichards/OSproject2/wiki/Simulator-Explanation)  
[Results](https://github.com/kenzierichards/OSproject2/wiki/Results)  

## Team Members:
Isaiah Jones  
Daniel Kantor  
MacKenzie Richards