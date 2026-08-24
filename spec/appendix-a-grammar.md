# Appendix A — Core Grammar (informative)

EBNF conventions: `|` alternation, `[x]` optional, `{x}` repetition (zero or
more), `"…"` literal keywords/tokens (case-insensitive), `NL` logical line end.
This grammar covers the core; it elides lexical details (Chapter 1), operator
precedence (§4.1), and conditional compilation.

```ebnf
CompilationUnit ::= [NamespaceDirective] {ImportsStmt} {TopDecl}
NamespaceDirective ::= "Namespace" QualifiedName NL
ImportsStmt     ::= "Imports" [Identifier "="] QualifiedName NL
QualifiedName   ::= Identifier {"." Identifier}

TopDecl     ::= ClassDecl | ToolboxDecl | ProgramDecl | StructureDecl
              | ChoiceDecl | EnumDecl | ActorDecl | SupervisorDecl | UnitDecl

-- Types ---------------------------------------------------------------
TypeExpr        ::= QualifiedName ["(" "Of" TypeArgs ")"] ["?"]
              | TupleType | FunctionType | TypeExpr "(" "Of" UnitExpr ")"
TupleType   ::= "(" TupleElem {"," TupleElem} ")"
TupleElem   ::= [Identifier "Type"] TypeExpr
FunctionType::= "Function" "(" "Of" TypeArgs ")" "Type" TypeExpr
              | "Sub" ["(" "Of" TypeArgs ")"]
TypeArgs    ::= TypeExpr {"," TypeExpr}
UnitExpr    ::= UnitFactor {("*" | "/") UnitFactor}
UnitFactor  ::= Identifier ["^" IntLiteral]

UnitDecl    ::= "Unit" Identifier ( "Symbol" StringLiteral
                                  | "=" [NumberLiteral "*"] UnitExpr ) NL

-- Classes -------------------------------------------------------------
ClassDecl   ::= [Visibility] ["Deferred" | "Frozen"] "Class" Identifier
                [TypeParams] NL
                {InheritsClause} [CreatesClause]
                {Member}
                [InvariantBlock]
                "End" "Class" NL
TypeParams  ::= "(" "Of" TypeParam {"," TypeParam} ")"
TypeParam   ::= ["In" | "Out"] Identifier ["Type" Constraint]
Constraint  ::= TypeExpr | "{" (TypeExpr | "New") {"," (TypeExpr | "New")} "}"

InheritsClause ::= "Inherits" TypeExpr NL
                   {("Rename" Identifier "To" Identifier
                    | "Redefine" Identifier
                    | "Prefer" Identifier) NL}
CreatesClause  ::= "Creates" Identifier {"," Identifier} NL

Member      ::= AttributeDecl | RoutineDecl | PropertyDecl | EventDecl
              | ChoiceDecl | EnumDecl | StructureDecl
AttributeDecl ::= Visibility ["Late"] ["WithEvents"]
                  ("Variable" | "Let" | "Const" | "Shared" "Variable")
                  Declarators NL
Declarators ::= Declarator {"," Declarator} ["Type" TypeExpr] ["=" Expr]
Declarator  ::= Identifier ["<" "Close" ">"]
Visibility  ::= "Public" ["To" QualifiedName {"," QualifiedName}]
              | "Private" | "Friend"

InvariantBlock ::= "Invariant" NL {AssertionClause}

-- Routines ------------------------------------------------------------
RoutineDecl ::= [Visibility] {Modifier} ("Sub" | "Function") Identifier
                [TypeParams] ["(" [Params] ")"] ["Type" TypeExpr]
                ( "=>" Expr NL
                | NL RoutineInner "End" ("Sub" | "Function") NL )
Modifier    ::= "Deferred" | "Frozen" | "Overrides" | "Impure" | "Receive"
              | "Once" ["(" ("Thread" | "Object") ")"]
RoutineInner::= [PurposeClause] [RequireBlock] {ExampleClause}
                [ "Do" NL ] {Statement}
                [EnsureBlock] [RescueBlock]
PurposeClause ::= "Purpose" StringLiteral NL
RequireBlock ::= "Require" ["Else"] ( AssertionClause
                                    | NL {AssertionClause} )
EnsureBlock  ::= "Ensure" ["Then"] ( AssertionClause
                                   | NL {AssertionClause} )
RescueBlock  ::= "Rescue" NL {Statement}
AssertionClause ::= [Identifier ":"] Expr NL
ExampleClause   ::= "Example" [Identifier ":"] Expr NL

Params      ::= Param {"," Param}
Param       ::= ["Copy" | "Alias"] ["Optional"] ["ParamArray"]
                Identifier "Type" TypeExpr ["=" ConstExpr]

PropertyDecl ::= [Visibility] ["ReadOnly"] "Property" Identifier
                 ["(" Params ")"] "Type" TypeExpr
                 ( ["=" Expr] NL                      -- auto-property
                 | "=>" Expr NL                       -- one-line ReadOnly getter
                 | NL [Getter] [Setter] "End" "Property" NL )
Getter      ::= "Get" ( "=>" Expr NL
                      | NL RoutineInner "End" "Get" NL )
Setter      ::= "Set" "(" Param ")" NL RoutineInner "End" "Set" NL

EventDecl   ::= [Visibility] "Event" Identifier ["(" [Params] ")"] NL
                [RequireBlock]

-- Other type declarations --------------------------------------------
ToolboxDecl ::= [Visibility] "Toolbox" Identifier ["Extends" TypeExpr] NL
                {Member} "End" "Toolbox" NL
ProgramDecl ::= "Program" Identifier NL
                {Member} "End" "Program" NL
StructureDecl ::= [Visibility] "Structure" Identifier [TypeParams] NL
                {Member} [InvariantBlock] "End" "Structure" NL
ChoiceDecl  ::= [Visibility] "Choice" Identifier [TypeParams] NL
                {VariantDecl} {Member} [InvariantBlock]
                "End" "Choice" NL
VariantDecl ::= Identifier ["(" Param {"," Param} ")"] NL
EnumDecl    ::= [Visibility] "Enum" Identifier NL
                {Identifier ["=" ConstExpr] NL} "End" "Enum" NL

ActorDecl   ::= [Visibility] "Actor" Identifier NL
                [CreatesClause] {Member} [InvariantBlock]
                "End" "Actor" NL
SupervisorDecl ::= [Visibility] "Supervisor" Identifier NL
                "Strategy" ("RestartOne"|"RestartAll"|"Escalate") NL
                ["MaxRestarts" IntLiteral "Per" Expr NL]
                {"Child" [Identifier "Type"] "New" CreationCall NL}
                "End" "Supervisor" NL

-- Statements ----------------------------------------------------------
Statement   ::= ( DeclStmt | AssignStmt | CallStmt | IfStmt | SelectStmt
                | ForStmt | ForEachStmt | DoStmt | WithStmt | CheckStmt
                | FailStmt | ReturnStmt | ExitStmt | ContinueStmt
                | RaiseEventStmt | AttachStmt | SendStmt | RetryStmt ) NL
DeclStmt    ::= ["Late"] ("Variable" | "Let" | "Const") ( Declarators
                | "(" Identifier {"," Identifier} ")" "=" Expr )
              | "Static" Declarators                 -- Sub-local, §6.5
AssignStmt  ::= Target ("=" | "+=" | "-=" | "*=" | "/=" | "&=") Expr
CallStmt    ::= Target ["(" [Args] ")" | Args] -- command style: bare args, statement position only
IfStmt      ::= "If" Expr "Then" ( Statement ["Else" Statement]
              | NL {Statement}
                {"ElseIf" Expr "Then" NL {Statement}}
                ["Else" NL {Statement}] "End" "If" )
SelectStmt  ::= "Select" ("Case" | "Match") Expr NL
                {CaseArm} "End" "Select"
CaseArm     ::= "Case" ( "Else" | Pattern {"," Pattern} ["When" Expr] ) NL
                {Statement}
Pattern     ::= Literal | "Nothing" | Expr "To" Expr | "Is" CompareOp Expr
              | Identifier ["(" PatternArgs ")"]      -- variant / binding
              | "(" Pattern {"," Pattern} ")"          -- tuple
              | Identifier "Type" TypeExpr                   -- type test
PatternArgs ::= [Identifier ":="] Pattern {"," [Identifier ":="] Pattern}
ForStmt     ::= "For" Identifier "=" Expr "To" Expr ["Step" Expr] NL
                LoopBody "Next"
ForEachStmt ::= "For" "Each" Identifier "In" Expr NL LoopBody "Next"
DoStmt      ::= "Do" [("While"|"Until") Expr] NL LoopBody
                "Loop" [("While"|"Until") Expr]
LoopBody    ::= {("Invariant" AssertionClause | "Decreases" Expr NL)}
                {Statement}
WithStmt    ::= "With" Expr NL {Statement} "End" "With"
CheckStmt   ::= "Check" AssertionClause
FailStmt    ::= "Fail" [Args]
ReturnStmt  ::= "Return" [Expr]
ExitStmt    ::= "Exit" ("Sub"|"Function"|"For"|"Do"|"Select")
ContinueStmt::= "Continue" ("For"|"Do")
RaiseEventStmt ::= "RaiseEvent" Identifier ["(" [Args] ")" | Args]
AttachStmt  ::= ("Attach" | "Detach") Target "," Expr
SendStmt    ::= "Send" Target "." Identifier ["(" [Args] ")" | Args]
RetryStmt   ::= "Retry"

-- Expressions (precedence per §4.1) ----------------------------------
Expr        ::= see chapter 4; notable prefix forms:
                "New" CreationCall ["With" "{" MemberInits "}"]
              | "AddressOf" QualifiedName
              | "Try" Expr | "Await" Expr | "Spawn" CreationCall
              | "Old" Expr                      -- Ensure clauses only
              | "If" "(" Expr "," Expr "," Expr ")"
              | "Select" "Match" Expr NL {ExprCaseArm} "End" "Select"
CreationCall::= TypeExpr ["." Identifier] ["(" [Args] ")"]
Args        ::= [Identifier ":="] Expr {"," [Identifier ":="] Expr}
```
