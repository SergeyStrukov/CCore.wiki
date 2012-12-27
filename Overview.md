**CCore** is a platform mainly for the development of real-time applications. It is distributed under the Boost Software License. You can use **CCore** to build host applications also, but without any real-time properties. We use the term "host application" to designate an application, running on a host machine, currently under OS Windows. "Stand-alone application" means an application, running on a stand-alone device. **CCore** is a multi-target platform, you can (and, in fact, must!) develop your own target (host or stand-alone) for your specific target device. Target includes compiler and tools, makefile rules and parts of source code, specific for the target.

**CCore** is implemented using C++11. It enables the full advantage of this renewed language for the embedded and real-time software development. You can also use it to build usual host applications. **CCore** is well-suited to develop a wide range of applications like servers, mathematical calculations or file-processing utilities. The number of them are supplied as supplementary tools. **CCore** is based on the comprehensive, type-rich library, well, **CCore**. That's the core part of the platform. The next part is **HCore** for host targets and **XCore** for stand-alone targets. On host targets we rely on an operating system to perform some tasks (like primary memory management, thread synchronization etc.). So a host target provides a tiny layer between **HCore** and OS system calls. But on a stand-alone target we implements these fundamental functions ourself. **XCore** is an implementation of this part for single-core CPUs.

**CCore** is designed as a compliant C++11 library. There are few places where we are using non-standard language extensions. As the result, there is no restriction on the compiler optimization level, unlike other OS cores. Another advantage is the platform-independence of the code.

1. [**CCore**](CCore)  
2. [**XCore**](XCore)   
3. [Printf](Printf)  
4. [Memory management](Memory-management)  
5. [Arrays, lists, trees](Arrays,-lists,-trees)  
6. [Synchronization primitives](Synchronization-primitives)  
7. [Packets](Packets)  
8. [**PTP**](PTP)  
9. [**DDL**](DDL) 
10. [LR1 parser generator](LR1-parser-generator) 

Much more information can be found in the HTML documentation, included in the project.

[Author](Author)