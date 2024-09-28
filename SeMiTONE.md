The following diagram describes the structure of the project.

```mermaid
---
title: SeMiTONE
config:
  look: handDrawn
  theme: neutral
---
classDiagram
    
    direction LR

    class lit {
        -x: long
        +operator!() lit
    }

    class constr {
        +propagate(const lit& p) bool
        +get_reason(const lit& p) vector~lit~
    }

    class sat_core {
        +new_var() long
        +new_clause(vector~lit~ &&lits) bool
        +value(long v) lbool
        +value(const lit& p) lbool
        +assume(const lit& p) bool
        +propagate() bool
        +pop()
        +new_theory(...args) T
        -enqueue(const lit& p, const constr& c)
        -pop_one()
        -analyze(constr &cnfl, vector~lit~ &out_learnt, size_t &out_btlevel)
        -record(vector~lit~ lits)
        -bind(var v, theory &th)
    }

    class theory {
        +propagate(const lit& v) bool
        +check() bool
        +push()
        +pop()
        #bind(var v)
        #record(vector~lit~ &&lits) bool
    }

    constr "1" *-- "2..*" lit
    sat_core "1" *-- "*" constr
    sat_core "1" *-- "*" theory
```
