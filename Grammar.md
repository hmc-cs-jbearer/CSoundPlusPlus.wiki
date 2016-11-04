# CSound++ Grammar

This grammar describes the complete CSound++ language, as it is currently
planned. The language has not yet been implemented, and the features described
in the grammar will be added in [[phases|Project-Plan#phase1]] over the next
few months.

```
<program> := <statement>*

<statement> := <declaration> | <instrument>

<declaration> := <ident> = <ident>
               | <ident> = <expr>
               | <ident> = <chain>
               | <ident>( <ident>* ) = <chain>
               | <ident> = <mux>
               | <ident>( <ident>* ) = <mux>

<instrument> := instr( <channels> ) = <chain>

<channels> := <ident>
            | <number>
            | <ident>, <channels>
            | <number>, <channels>

<chain> := { <component>* }

<component> := <ident>
             | <ident>( <params> )
             | <mux>

<mux> := <chain>* <ident>
       | <chain>* <ident>( <params> )

<params> := <ident>
          | <number>
          | <expr>
          | <ident>, <params>
          | <number>, <params>
          | <expr>, <params>

<expr> := <expr> + <term>
        | <expr> - <term>
        | <term>

<term> := <term> * <factor>
        | <term> / <factor>
        | <factor>

<factor> := <ident> | <number> | ( <expr> ) | <factor> ^ <factor>
```
