Well designed container classes are extremely important in software development.
**CCore** provides a rich variety of arrays, lists and trees.  

# Arrays.

**TempArray** is the simplest of arrays. It is applicable only to POD types. This container combines stack storage and dynamic storage to speed up the array construction/destruction for a short lengths. It is useful  if you need a temporary buffer with expected short length in the most cases.

**SimpleArray** is another "simple array". It is applicable to (almost) any types. 
**SimpleArray** allocates space dynamically. 

**DynArray** is the "main" of Arrays. It stores elements in a memory space with some reserved memory behind. It allows extend the range of elements, if there is extra memory. If not and the element type supports moving, then the array extension can be performed with either the memory block extension (using **MemExtend()**) or the total reallocation with moving content. You can also release the extra memory. All details of the array functionality can be customized using the second template argument, which is an **Algorithm Package** of array algorithms. You cannot change heap functions though. 
The only mandatory requirement on the element type is the destructor must not throw exceptions.
Some methods, however, applies additional (natural) requirements.
Alone with standard methods, **DynArray** has a bunch of methods to initialize and control the array content. 

**RefArray** and **AtomicRefArray** are copyable arrays with efficient copy constructors. It's required, that the element type is copyable. Multiple copies of arrays may share the same state. The state has a reference counter, which is used to end its life-time. The only difference between **RefArray** and **AtomicRefArray** is the former uses the atomic reference counting to be viable in a multi-threaded environment. 
**RefArray** has a simulated value semantic. It means that you may consider different copies of an array as independent variables, despite they may share the state. That is because **RefArray** provides only a constant access to elements. So far you don't violate this constantness (using the **const-cast**, for example), you may safely assume the each copy is different. To modify an array you have to call the method **modify()**. This method "unshares" the array, if necessary, and gives a non-constant access to elements. 
**RefArray** methods are mostly the same as **DynArray** methods. The differences are: index and range access methods gives only the constant access, and the new class-specific method **modify()** exists. 

**Collector** is not an array! The purpose of this container is to be an efficient collector of elements. This container stores a sequence of elements in a list of arrays. So appending and extending operations are the most efficient. At desired moment you can copy or move this sequence into true array. Or you can "flat" the **Collector** itself. 

# Lists.

There are several kinds of lists in C++. List can be a container (non-intrusive lists). List can also be a set of elements, where each element contains links to neighbor elements. List can be single linked or double linked, linear or circular. The linear list controller can contains pointer to the top of the list or two pointers to the first and the last elements. 

**CCore** provides implementation of algorithms of intrusive lists. Intrusive lists are mandatory for many tasks, including system core tasks, because they don't require a memory allocation, they extremely efficient and can be used in such contexts where a memory allocation is impossible or not desirable. 
Non-intrusive lists can be built atop on these algorithms. 

Lists are built using links:   

    /* struct SLink<T> */ 
    
    template <class T> 
    struct SLink
     {
      T *next;
      
      template <SLink<T> T::* LinkMember>
      struct LinearAlgo;
    
      template <SLink<T> T::* LinkMember>
      struct CircularAlgo;
     };
    
    /* struct DLink<T> */ 
     
    template <class T> 
    struct DLink
     {
      T *next;
      T *prev;
      
      template <DLink<T> T::* LinkMember>
      struct LinearAlgo;
    
      template <DLink<T> T::* LinkMember>
      struct CircularAlgo;
     };
    
It's very simple classes, **SLink** contains the next pointer for a single linked lists, **DLink** contains two pointers: next and prev, for a double linked lists. 

To make a list you define a list node as following: 

    struct Node
     {
      SLink<Node> link;
    
      ....
     };

Then you can use list algorithms: 

    typedef SLink<Node>::LinearAlgo<&Node::link> Algo;

One node can include several links of different types. It allows include such node in several lists simultaneously. 

# Trees.

Binary trees is an important class of data structures. Tree consists of a set of elements, each element has a unique key. Keys are comparable and form a linear ordered set. Tree has a root element and two subtrees: Lo and Hi. Elements in the Lo subtree have a lower keys than the root element has. The same way, elements in the Hi subtree have a higher keys than the root element has.

Tree operations complexities are O(tree height). To be efficient, tree must have a limited height. To achieve this there are different methods. We use two most important of them: **Radix Tree** and 
**Red-Black Tree**. The first is applicable to the key types with the limited value range, like integral types. 

Trees are useful for building maps. Map is a collection of pairs: **(key,value)**. The main purpose of map
is the efficient search of value with the given key.

**CCore** provides a variety of intrusive trees, the same way as a lists. **CCore** has four kind of tree links, each with a tree algorithms sets. 
