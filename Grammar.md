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

<channels> := <expr>, <channels>
            | <expr>

<expr> := | <chain>
          | <chain>* <ident>
          | <chain>* <ident> ( <params> )
          | <expr> + <term>
          | <expr> - <term>
          | <term>

<chain> := { <expr>* }

<params> := <expr>, <params>
          | <expr>

<term> := <term> * <factor>
        | <term> / <factor>
        | <factor>

<factor> := ( <expr> )
          | <ident> ( <params> )
          | <ident>
          | <number>
```
