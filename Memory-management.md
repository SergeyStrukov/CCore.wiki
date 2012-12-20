**CCore** uses its own memory management subsystem. We don't rely on the standard malloc/free or new/delete, provided by C++ compiler support libraries. In fact, in **XCore** targets it is recommended to build these libraries based on **CCore** memory allocation functions. This is because we need much more from the heap, namely: 

* additional memory functions, like MemExtend() or MemShrink(), 
* accounting functions to watch the memory usage, 
* some protection from invalid arguments, 
* speed!, more speed!, 
* for **XCore** we need several heaps for the interrupt context and for special memory regions. 

The heart of **CCore** heaps is the class **RadixHeap**. This class implements a radix-tree based heap atop on a primary memory management facility. The heap is maintained in the one or several large blocks of memory, obtained dynamically from the OS, or fixed in the memory. **RadixHeap** is the real-time heap. Its operations has a time execution limit, assuming there is no primary memory management functions calls. In practice, the cost of allocation and deallocation memory functions is a 100s CPU clocks. This heap is also best-fit and provides a protection from wrong memory block address arguments. If you try to free a memory at an arbitrary address, then it's very likely the abort will be called. 

Been a general purpose global object, **CCore** heap is a mutex-protected. In **HCore** primary large blocks of memory are obtained from the OS. In **XCore** it is a single fixed block of memory, provided by the target. During uninitialization, **CCore** heap calls abort if not all allocated memory blocks were released. 

Here is the basic memory function list: 
 
    void * TryMemAlloc(ulen len) noexcept;
    
    void * MemAlloc(ulen len);
    
    ulen MemLen(const void *mem);       // mem may == 0
    
    bool MemExtend(void *mem,ulen len); // mem may == 0
    
    bool MemShrink(void *mem,ulen len); // mem may == 0
     
    void MemFree(void *mem);            // mem may == 0
    
    void MemLim(ulen limit);
    


