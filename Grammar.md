# CSound++ Grammar

This grammar describes the complete CSound++ language, as it is currently
planned. The language has not yet been implemented, and the features described
in the grammar will be added in [[phases|Project-Plan#phase1]] over the next
few months.

```
<program> := <statement>*

<statement> := <import> | <assignment> | <instrument>

<import> := import " <filename> "

<assignment> := <ident> = <expr>
              | <ident>( <empty> | <param_list> ) = <expr>

<params> := <empty> <param_list>

<param_list> := <ident>, <param_list>
              | <ident>

<instrument> := instr( <channels> ) = <expr>

<channels> := <expr>, <channels>
            | <expr>

<expr> := | <block>
          | parallel <block>
          | <expr> + <term>
          | <expr> - <term>
          | <term>

<block> := { <expr>* }

<term> := <term> * <factor>
        | <term> / <factor>
        | <factor>

<factor> := ( <expr> )
          | <ident> ( <args> )
          | <ident>
          | <number>

<args> := <empty> | <arg_list>

<arg_list> := <expr>, <arg_list>
            | <expr>
```
