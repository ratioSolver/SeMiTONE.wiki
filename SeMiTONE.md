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

    class lbool {
        <<enumeration>>
        True
        False
        Undefined
    }

    class lit {
        -x: ulong
        +op!() lit
        +sign() bool
        +var() var
    }

    class constr {
        +propagate(lit p) bool
        +get_reason(lit p) vector~lit~
    }

    class sat_core {
        -watches: vector~vector~constr~~
        -assigns: vector~lbool~
        -reason: vector~constr~
        -level: vector~uint~
        -prop_queue: queue~lit~
        -trail: vector~lit~
        -trail_lim: vector~uint~
        -binds: vector~set~theory~~
        +new_var() var
        +new_clause(vector~lit~ lits) bool
        +value(var v) lbool
        +value(lit p) lbool
        +assume(lit p) bool
        +propagate() bool
        +pop()
        +new_theory(...args) T
        -enqueue(lit p, constr c)
        -pop_one()
        -analyze(constr cnfl, vector~lit~ out_learnt, size_t out_btlevel)
        -record(vector~lit~ lits)
        -bind(var v, theory th)
    }

    class theory {
        +propagate(lit v) bool
        +check() bool
        +push()
        +pop()
        #bind(var v)
        #record(vector~lit~ lits) bool
    }

    constr "1" *-- "2..*" lit
    sat_core "1" *-- "*" constr
    sat_core "1" *-- "*" theory
```
