## Graphs

![graph1](https://user-images.githubusercontent.com/9440176/101271415-7b459080-3750-11eb-8f68-299c998c273f.png)
This is our graph showing service times versus execution order for all our scenarios as they were all seeded with the same value of 1. Our system used FIFO scheduling so this is a graph we expected to see as there is seemingly no order between order of execution of processes and service times. Since the processes were randomly generated we would not expect to see any order of service times and execution

![graph2](https://user-images.githubusercontent.com/9440176/101271425-8a2c4300-3750-11eb-9e89-6380fbecf9fb.png)
This is our graph showing order memory requirements versus order of execution. These memory requirements were randomly generated but as you can see in the graph there is no single process that takes up a large portion of the 10,000 KB of memory possible. There is no ordering of memory requirements and order of execution because we used FIFO scheduling

## Seed Value & Other Process Facts 
Used the same seem value across all scenarios

Seed Value: 1

Average Service Time: 501,750,504,655 cycles


## Scenario 1
* Execution Time: 253,644 nanoseconds

## Scenario 2
* Execution Time: 158,304 nanoseconds

## Scenario 3
* Execution Time: 389,027 nanoseconds

## Scenario 4
* Execution Time: 10,329,545 nanoseconds

## Process Completion Under Memory Constraints
Constraining the memory increased the amount of time required for scenarios to complete. Scenario 2 completed in 158,304 nanoseconds and was very efficient because all processes could be loaded into memory and there were less times where the system had to attempt to malloc processes. Scenario 3 was slightly less efficient than scenario 2 since it had less memory. While many processes could be loaded into memory at once there were times where some processes had to be loaded into memory later into execution resulting in more attempted mallocs, meaning that execution was around double the length of scenario 2. Scenario 4 was where you could really see the effects of the memory constraints as it took around 65 times longer than scenario 2. Much of the reason that this exponential increase of execution took place was because at points not all 4 processors were running. Since the memory was so small there were times where the entire memory block was taken up by only a singular process so only 1 process could be running a process. This resulting in high inefficiencies in the program. This combined with the increased usage of the malloc method results in a scenario that took much longer than the previous 2 scenarios. 

## Interesting to Note
We found it very interesting that our implementation of malloc and free in scenario 2 actually functioned faster than the existing malloc and free functions. While we don't know exactly why this is we imagine this is because there is a lot more system memory to be checked to store processes in so it might take slightly longer than traversing a maximum of 10,000 times each time the malloc function is called resulting in the slightly longer time of execution. 
