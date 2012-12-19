Yes. Finally, with C++11 we can implement it properly.

    template <class P,class ... TT>
    void Printf(P &&out,const char *format,const TT & ... tt);
    
    template <class P,class ... TT>
    void Putobj(P &&out,const TT & ... tt);
    
    template <class P,class ... TT>
    void Putch(P &&out,TT ... tt);

And now it looks like:

    Printf(Con,"--- #10l; ---\n",12345);
    Printf(Con,"--- #10i; ---\n",12345);
    Printf(Con,"--- #10r; ---\n",12345);
    Printf(Con,"--- #+10.5l; ---\n",12345);
    Printf(Con,"--- #+10.hi; ---\n",12345);
    Printf(Con,"--- #10.hi; ---\n",-12345);

**CCore** printing infrastructure is smart, flexible and powerful. It is not limited by basic types.
It supports printing options. It is highly customizable both for printing devices and for printed types.
