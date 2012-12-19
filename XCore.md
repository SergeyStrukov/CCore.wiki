**XCore** is a multi-task core for embedded systems. It is combined with the **CCore** library. The core is designed for single-core CPU systems. 

**XCore**: 

1. provides a rich set of synchronization objects and a simple way to construct additional ones,    
2. implements priority inheritance and deadlock detection for mutexes,   
3. task scheduler switches on high frequency (10 kHz for IXDP465 platform), that provides fine-grained task  execution, ensure the system is highly responsive,   
4. scheduler supports task priority relaxation, that protects low priority tasks from complete execution hold-on,   
5. full support for C++11,   
6. no limitation for compiler optimization level,   
7. clear target requirements.   
