**DDL** — data definition language. It is designed to represent abstract linked data in a textual form. **DDL** has a C-style syntax. Here is a short example of a parser state machine representation, expressed in **DDL**:  

    struct State
     {
      StateIndex state;

      struct Transition { NTIndex ntt; State *state; } [] transitions;

      struct Final { TIndex t; Rule *rule; } [] finals;
     };
    
    State[22] StateTable=
     {
      { 0 ,
       {
        { 1 , StateTable+1 },
        { 5 , StateTable+2 },
        { 6 , StateTable+3 },
        { 7 , StateTable+4 },
        { 8 , StateTable+16 }
       },
       {
        { 1 , RuleTable+0 },
        { 5 , RuleTable+0 }
       }
      },
    
    ....
