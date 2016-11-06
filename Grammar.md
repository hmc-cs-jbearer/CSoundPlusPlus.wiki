# CSound++ Grammar

This grammar describes the complete CSound++ language, as it is currently
planned. The language has not yet been implemented, and the features described
in the grammar will be added in [[phases|Project-Plan#phase1]] over the next
few months.

```
<program> := <statement>*

<statement> := <assignment> | <instrument>

<assignment> := <ident> = <expr>
              | <ident>( <ident>* ) = <expr>

<instrument> := instr( <channels> ) = <expr>

<channels> := <ident>
            | <number>
            | <ident>, <channels>
            | <number>, <channels>

<expr> := | <ident>
          | <arith_expr>
          | <chain>
          | <mux>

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

<arith_expr> := <arith_expr> + <term>
        | <arith_expr> - <term>
        | <term>

<term> := <term> * <factor>
        | <term> / <factor>
        | <factor>

<factor> := <ident> | <number> | ( <arith_expr> ) | <factor> ^ <factor>
```
