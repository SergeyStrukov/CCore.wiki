Multi-threaded applications are impossible without a thread execution coordination. This is achieved with help of synchronization objects. A synchronization class has a set of methods, some of them may block execution of the calling thread, until some condition is met. Another methods can release threads, blocked on the object.

Blocking methods usually have four variants: try-variant which don't block, main variant without timeout, and timed variants with **MSec** timeout and with **TimeScope** timeout. The variant without timeout always successful (but may block indefinitely). Other variants returns the **bool** return value, which indicates if the method was successful.

Releasing methods in **XCore** usually have three variants: common variant can be called only in a task context, "_int" variant can be called only in the interrupt context and "_any" variant can be called in any context.

A releasing method often have the associated method, which returns a **Function** object, bound with the call of the correspondent releasing method. 

    // give
    
    void give();
    
    // functions
       
    Function<void (void)> function_give() { return FunctionOf(this,&Sem::give); }
    

If several threads are blocked on a synchronization object, then they are organized in a priority queue. When one thread should be released, the most prioritized thread is picked up. The thread priority counts first, the order of putting into the queue counts last. If the priority of the released thread is higher, than the priority of the running thread, thread switch happens immediately. 

Two most classical synchronization classes are **Mutex** and **Sem**. There are other not classical but highly demanded synchronization classes in **CCore**: **Event**, **MultiSem**, **MultiEvent**, **AntiSem**, **ResSem**.
