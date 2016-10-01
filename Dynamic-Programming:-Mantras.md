```
Every dynamic program has an underlying dag structure: think of each node 
as representing a subproblem, and each edge as a precedence constraint on 
the order in which the subproblems can be tackled. Having nodes u1.....uk 
point to v means subproblem v can only be solved
once the answers to u1....uk are known.
```