# Calypso Design Document 4: Syntax

The following is an informal specification of the syntax of Calypso as
implemented right now.

```
Ident = (Xid_Start | "_") Xid_Continue*

Digit = "0" .. "9"

NumeralSuffix = ("i" | "u") ("8" | "16" | "32" | "64" | "ptr")

Numeral = "0d" ("0" .. "9" | "_")+ NumeralSuffix?
        | "0x" ("0" .. "9" | "A" .. "F" | "a" .. "f" | "_")+ NumeralSuffix?
        | "0o" ("0" .. "7" | "_")+ NumeralSuffix?
        | "0b" ("0" | "1" | "_")+ NumeralSuffix?
        | ("1" .. "9") ("0" .. "9" | "_")* NumeralSuffix?

;; TODO: escape sequences
String = "\"" (AnyCharacter - "\"") "\""

;; Implicitly ignored between following productions
<IGNORE> = " " | "\t" | "\x0C"

Comment = "//" (AnyCharacter - "\n") ("\n" | <eof>)?
Nl      = "\r\n" | "\n"
Break   = (Nl | Comment)+

Type<nl> = "U"? "Int" ("8" | "16" | "32" | "64" | "Ptr")?
         | "String"
         | "Bool"
         | "Array" Type<nl>
         | "Option" Type<nl>
         | "Unit"
         | Modality Type<nl>
         | Ident
         | "(" Type<Break> ")"
         | nl? Type<nl> nl?

Modality = "ref" | "ref mut" | "ref imm"
         | "unique"
         | "shared imm" | "shared mut"

Expr<nl> = Ident | Numeral | String
         | "true" | "false"
         | "()"
         | Expr<nl> BinOp Break? Expr<nl>
         | UnOp Break? Expr<nl>
         | Expr<nl> "." Break? Ident @prec(left, 140)
         | "match" Expr<Break> "with" MatchCases "end"
         | "do" Block "end"
         | "let" Break? Ident (Break? (Ident | ("(" Ident : Ty<Break> ")")))* (":" Ty)?
           "=" Expr<Break> "in" Break? (Expr<nl> @prec(5))
         | "{" Break? (Ident ":" Expr<Break>)
               ("," Break? Ident ":" Expr<Break>)* ","? Break? "}"
         | Expr<nl> Expr<nl> @prec(left, 130)
         | nl? Expr<nl> nl?

Stmt = "let" Break? "mut"? Break?
       Ident (Ident | ("(" Ident : Ty ")"))* (":" Ty)?
       "=" Expr<Break>
     | Expr<>

Block = Break? Stmt ((Break | ";") Stmt)* Break?

MatchCases = "|"? MatchCase ("|" MatchCase)*
MatchCase  = Pattern<Break> "->" Block

Pattern<nl> = Ident | Numeral | String
            | "true" | "false"
            | "()"
            | "_"
            | Ident "{" Break? (Ident ":" Pattern<Break>)
                        ("," Break? Ident ":" Pattern<Break>)* ","? Break? "}"
            | Ident (Pattern<nl>)+
            | nl? Pattern<nl> nl?

BinOp = "="  @prec(right, 10)
      | "||" @prec(left,  20)
      | "&&" @prec(left,  30)
      | ("==" | "!=" | "<" | "<=" | ">" | ">=") @prec(left, 40)
      | ("+" | "-")       @prec(left,  90)
      | ("*" | "/" | "%") @prec(left,  100)
      | "**"              @prec(right, 120)

UnOp = ("+" | "!") @prec(110)

Item = "type" Break? Ident Break? "=" Break? TypeDefn
     | "let" Break? Ident (Break? (Ident | ("(" Ident : Ty<Break> ")")))* (":" Ty)?
       "=" Expr<Break>
     | Break? Item Break?

TypeDefn = "|" Variant (Break? "|" Break? Variant)*
         | "{" Break? (Ident ":" Type<Break>)
               ("," Break? Ident ":" Type<Break>)* ","? Break? "}"
         | Type<>

Variant = Ident "{" Break? (Ident ":" Type<Break>)
                    ("," Break? Ident ":" Type<Break>)* "," Break? "}"
        | Ident Type<>+
        | Ident
```
