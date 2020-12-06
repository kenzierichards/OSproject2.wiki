## createProcess.cpp
The simulator begins by creating the processes necessary for all the scenarios to run. The user will input their desired input and then the distribution of possible values for randomly generated service times and memory requirements are set. An array of size 40 is then created to store each processes memory requirements. The array at then populated at each index with a value of 0 to ensure each process has at least 1 KB of memory requirement. 
````
while(total != 10000){
    if(i == 40){
        # i = 0;
    }

    int value = values2(seed);
    processMemReq[i] = processMemReq[i] + value;
    total = total + value;
     
    if(total > 10000){
        break;
    } 
    i++;
}

````

Then a while loop is run which for each process randomly generated a value between 0 and 249 and added to that processes position in the array. Once all 40 processes have had a value randomly generated it good back to generate memory requirements for process 1 and so on. This loop will run until the total memory requirements is 10,000 or over KB. If the total memory requirements is over 10,000 then the last process memory requirements accessed will have its memory requirement subtracted by one until the total memory is 10,000 KB. The processes are then put into a queue to resemble FIFO scheduling and then the scenarios are called. 

## Scheduling
Scheduling by FIFO for all our processes works the same. First, it checks whether all 40 processes have completed if it hasn't then the loop continues. It then checks whether each processor is currently running a process and if it is then the process continues running. If one of the processes on a given processor finishes then it frees that process. Once a process finishes on a processor there will be an attempt to malloc more processes into memory and the processor will attempt to take a process from the queue of processes loaded on memory as long as the queue is not empty. Information is then taken from that process in the loaded queue and that process will be assigned to the processor using that information. That process is then popped from the loaded queue as it is now loaded onto the processor

## my_malloc()
Our malloc function works by using an array that is the size of KB that memory is supposed to be. A value of 0 at a given position in the array means that spot is open and a value of 1 at a given position the array means that the spot is not open. The method will first check if the memory requirements of the process is larger than the size of the total memory, if it is then that process is rejected. If the process can fit in memory then the method loops through all the positions in the array. If the value in a position is 0 then the variable consecutive is increased by one, the first consecutive found is the start position of the process in memory. Once there are enough consecutive 0's so that it equals its memory requirement a solution is found and the process is loaded into memory. If there is a 1 in between 0's then the 0's are not consecutive and consecutive will be reset to 0. If the entire array has been looped through and no solution is found then that is noted and the process is not loaded into memory.

## my_free()
Our free function works by receiving the start value of the process that needs to be freed. It then loops from that position in the memory array until the end position of the process in memory and sets all the values in the positions that the process was located to 0 to note that those memory positions are now open

## try_malloc()
This is the function called every time a process finishes and the system attempts to malloc new processes in the freed slots. This method will loop until a process is found that cannot be added to memory and while the waiting processes queue is not empty. It starts by trying to malloc the process at the top of the queue and it is malloced then it saves the start and end points of the process in memory and takes the process out of the processes waiting queue. If a process that attempts to be malloced cannot because there is no room then it breaks out of the while loops so no more processes can attempted to be malloced and will be run again when a process is later freed. 

**struct.h**
---
This is where all the structs used in this project are defined. Structs are a way of storing multiple variables in a single block of memory. We use structs in order to store in 3 different situations throughout our project

The first struct we use is called data, which looks like this: 
````
struct data{ 
    data(long sp, long r, int p, long se, int mem) : speed(sp), remainingServiceTime(r), processID(p), serviceTime(se), memReq(mem){}
    long speed;
    long remainingServiceTime;
    long processID;
    long serviceTime;
    int memReq;
};
````
We use this struct to store the speed that the process is executing on its assigned processor, how much service time the process has left after it has gone through its cycles to allow another process to run on another processor, process ID of the process, the initial value of the service time and the memory requirements of the process. The values in this struct are received by our processor classes and is returned back to the scheduling class to be called again until the process finishes.

The second struct we use is called node, which looks like this: 
````
struct node{
    node(long long s, int m, int i) : serviceTime(s), memoryReq(m), processID(i){}
    long long serviceTime;
    int memoryReq;
    int processID;
};
````

This struct is used to store in the queue that we use to store the processes for the FIFO scheduling algorithm. It stores the service time that was generated, the amount of memory the process requires, and the process ID of the process. We store the nodes in the queue created when the process is created. We can access each value in the struct by either looking at the one stored at the front of the queue or other we can look at other structs values by popping the first node off of the queue, making another node the first in the queue.

**processor(1,2,3,4).cpp**
---
All of our processors function exactly the same.
````
data processor(long speed, long sTime, int processID, long serviceTime, int memReq){
    if(sTime > speed * 1000000000){
        sTime = sTime - (speed * 1000000000);
        return data(speed, sTime, processID,  serviceTime, memReq);     
    }
    else{    
        return data(speed, 0, processID, serviceTime, memReq);
    }
}
````
The processor receives the speed it is supposed to function at, which in our case is 3GHz for all processors. It also recieves how much service time the process has remaining, the ID of the process it was running, original service time that the process began with and the memory requirements of the process. It checks if the remaining cycles on the process is greater then the amount of the cycles per second the processor runs at. If the remaining cycles was greater it subtracts the amount of the cycles per second the processor ran at and then returns that value so it can be run again. If the remaining cycles was less than the cycles per second the processor runs at then the process is over after its execution so returns 0 cycles remaining to where it was called. 
