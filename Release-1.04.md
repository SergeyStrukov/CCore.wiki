### New features.

1. Algorithms for iteration over unique elements and ranges of unique elements.  
**CCore/inc/algon/SortUnique.h**

2. Helpers for creation and destruction objects with custom memory allocators.  
**CCore/inc/NewDelete.h**

3. Implementation of container of optional object fields.  
**CCore/inc/Optional.h**

4. Signal and multi-signal framework for signal-driven programming.  
**CCore/inc/Signal.h**  
**CCore/inc/MultiSignal.h**

5. Universal "message-queue" framework.  
**CCore/inc/DeferCall.h**

6. Object collection with Garbage Collector.   
**CCore/inc/ObjectDomain.h**

7. Polymorph pointer.  
**CCore/inc/AnyPtr.h**

8. Typed DDL data mapping.  
**CCore/inc/ddl/DDLTypedMap.h**  
tool **DDLTypeSet**

### Incremental updates.

1. **IndexOf** to pick the index of the type from the type list is added.  
**CCore/inc/gadget/Meta.h**

2. Simple helper **NoThrowFlagsBase** is added.  
**CCore/inc/ArrayAlgo.h**

3. Extra base algorithms and support for reverse ranges are added.  
**CCore/inc/algon/BaseRangeAlgo.h**

4. Reverse range **Sort()**-s are added.  
**CCore/inc/Sort.h**

5. **RangeCmpBy()** is added.  
**CCore/inc/Cmp.h**

6. DDLEngines are updated, processing pretext is added.  
**CCore/inc/ddl/***

7. **LangLR1** and **ParserGen** tools are updated. Generated file structure is changed.
Structure definitions are moved out, finals are added explicitly.

8. More improvement and documentation additions.
 

