## Scenario 1
* Execution Time: 253,644 nanoseconds

## Scenario 2
* Execution Time: 158,304 nanoseconds

## Scenario 3
* Execution Time: 389,027 nanoseconds

## Scenario 4
* Execution Time: 10,329,545 nanoseconds



## Time to Complete
* Scenario 1: 253644 nanoseconds
* Scenario 2: 158304 nanoseconds
* Scenario 3: 389027 nanoseconds
* Scenario 4: 10329545 nanoseconds

## Process Completion Under Memory Constraints
In scenarios in which memory was constrained, an incoming process replaced a process only after its completion. This led to significantly longer times to complete these processes -- scenario 3 more than doubled the time the first-fit algorithm took to run without memory constraints, and the final scenario almost tripled the time of scenario 3 to fit in each randomly generated process.

## Process Schedule Ordering
Our implementation of the first-fit algorithm inserted each incoming process in the first hole of an adequate size, starting from the top of memory. In all scenarios, our algorithm followed this logic. In situations where memory was constrained, an incoming process would enter a hole that was recently vacated by a process that finished running.

## Process Statistics 
Our process memory requirements ranged from 611KB to 24KB. Because the time to complete increased exponentially for each scenario, the service time of each process increased once memory filled up and a process had to deallocate to make room for a new process.

### Seed Values
We used the seed value of 1 for each scenario.