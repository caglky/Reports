## Operatıng Systems Basics (OS Fundamentals)

## Introduction 

Operating systems are one of the most fundamental conponents of modern computing systems. Every application we use, from simple programs to complex machine learning systems, relies on an operating system to function properly. Understanding how an operating system works helps developers write more efficient, scalable, and reliable software. 

This report focuses on key operating system concepts such as the kernel, processes and threads, memory management, and CPU scheduling. These concepts are especially important for understanting how software interacts with hardware and how computational resources are managed.

## Kernel 

The kernel is the core component of an operating system. It acts as an interface between the hardware and the software, managing communication between applications and the physical resources of a computer.

``` bash 
User -> Program -> Kernel -> Hardware
```

The kernel is responsible for several cricital tasks:
- Managing CPU usage
- Handling memeory allocation
- Controlling input and output operations
- Managing preprocesses and system calls 

In simple terms, the kernel ensures that different programs can run safely and efficiently without interfering with each other.

For example, when multiple applications are running at the same time (such as a browser, a code editor, and a music player), the kernel decides how the CPU and memory are shared between them.

## Process vs Thread

A process is a program that is currently running. Each process has its own memory space and system resources. Processes are isolated from each other, which increases stability and security.

A thread is a smaller unit of execution within a process. Multiple threads can exist withing the same process and share the same memory. 

```bash 
 Feature  |   Process    |  Thread 
----------  -------------  ---------
 Memory   |   Seperate   |  Shared
 Speed    |   Slower     |  Faster         
 Safety   |  More Secure |  Less Isolated  

```
Threads allow programs to perform multiple tasks at the same time (multithreading), which improves performance. However, since threads share memory, improper handling can lead to issues such as data corruption.

Processes are safer but require more system resources.

## Memory Management

Memory management is the process of controlling and coordinating how memory is allocated and used by different programs.

The operating system ensures that:
- Each process gets enough memory to run
- Processes do not overwrite memory to run
- Memory is used efficiently

One important concepts is virtual memory, which allows the system to use disk space as an extension of RAM. This makes it possible to run larger programs even when physical memory is limited.

Memory management is especially important in data-heavy applications such as machine learning, where large datasets and models require efficient memory usage.

## CPU Scheduling

CPU scheduling determines which process runs at the given time. Since multiple processes compete for CPU time, the operating system must decide how to allocate it efficiently.

Some common scheduling algorithms include: 
- First Come First Serve (FCFS) : Processes are executed in the order they arrive 
- Round Robin : Each process gets a small time slice in rotation
- Priority Scheduling : Processes with higher priority are executed first

CPU scheduling affects: 
- System performance 
- Reponsiveness 
- Fairness between processes

## Conclusion

Operating systems play a crucial role in modern computing by managing hardware resources abd enabling applications to run efficienlty. Concepts such as kernel, processes and threads, memory management, and CPU scheduling are fundamental to understanding how software operates in real-world environments.