**draft**

#### LEXICAL BNF

    NUMBER              ::=
    BOOLEAN             ::= 'true' | 'false'
    NAME                ::=
    RAW_STRING          ::= "'" ...
    INTERPOLATED_STRING ::= '"' ... ('{' ... '}')* ... '"'
    REGEXP              ::= '/' ... '/'

    LOGIC_OP            ::= 'and' | 'or' | 'xor'
    REL_OP              ::= '==' | '!=' | '<=' | '>=' | '<' | '>' | '=~'
    ADD_OP              ::= '+' | '-'
    MUL_OP              ::= '*' | '/' | 'shl' | 'shr'
    BIT_OP              ::= '&' | '|' | '^'

#### SYNTAX BNF

    unit         ::= importDecl* varDecl* handlerDecl*
    importDecl   ::= 'import' NAME ['from' STRING] ';'
    varDecl      ::= 'var' NAME '=' expr ';'
    handlerDecl  ::= 'handler' NAME '{' stmt '}'

    expr         ::= equExpr
    logicExpr    ::= relExpr (('and' | 'or' | 'xor') relExpr)*
    relExpr      ::= addExpr (REL_OP addExpr)*
    addExpr      ::= mulExpr (ADD_OP mulExpr)*
    mulExpr      ::= powExpr (MUL_OP powExpr)*
    powExpr      ::= primaryExpr (('**' primaryExpr)*
    primaryExpr  ::= literalExpr
                   | '(' expr ')'
                   | NAME
    literalExpr  ::= NUMBER
                   | BOOLEAN
                   | STRING
                   | REGEX

    stmt         ::= compoundStmt | ifStmt | matchStmt
    compoundStmt ::= '{' stmt* '}'
    ifStmt       ::= 'if' expr stmt ['else' stmt]
    matchStmt    ::= 'match' expr '{' matchBlock* '}'
    matchBlock   ::= 'on' (STRING | REGEX) 'do' stmt

