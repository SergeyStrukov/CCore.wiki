The major new feature in this release is a new target -- **WIN64**.

### New features.

1. The new target **WIN64** to support development on 64-bit Windows platforms. This target
is based on **cygwin64**. 

### Minor updates.

1. **AnyPtr** is improved. **AnyPtr_const::operator +** is fixed. Methods **hasType()**, **castPtr()**,
 **applyFor()** and **print()** are added.  
  **CCore/inc/AnyPtr.h**

2. **ElementPool** methods **cat()** and **shrink_extra()** are added. **MemPool** method **shrink_extra()** is added.  
  **CCore/inc/ElementPool.h**

3. Fixed some destructors declaration to satisfy C++11 standard requirements.  
  **CCore/inc/Exception.h**

