Yes. Finally, with C++11 we can implement it properly.

    template <class P,class ... TT>
    void Printf(P &&out,const char *format,const TT & ... tt);
    
    template <class P,class ... TT>
    void Putobj(P &&out,const TT & ... tt);
    
    template <class P,class ... TT>
    void Putch(P &&out,TT ... tt);

