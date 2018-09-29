# Preparation

The source code file `test.c` will be fed into Sage III by calling function `processOpenMP`.
At this point, the processed file is passed as `SgSourceFile*`.
The prototype of integration will be initially based on a minimum test case `#pragma omp parallel proc_bind (close);`.
Then three functions that `attachOmpAttributeInfo`, `postParisingProcessing`, and `build_OpenMP_AST` will be called to construct the ROSE AST.

# Parsing

Given the input that `SgSourceFile` pointer, `attachOmpAttributeInfo` will eventually output a list of `OmpAttribute` object.
It corresponds to the set of OpenMP pragmas.
The related functions are called as follows.

1. `attachOmpAttributeInfo`:

Starting point.
Convert the input into multiple `SgPragmaDeclaration*` objects via vector of `SgNode*`.

2. `omp_parser_init`, `omp_parse`:

Parse the input and create the `OmpAttribute` object.

3. `addOmpAttribute`:

Attach the newly generated attributes to `SgPragmaDeclaration*` object.

**PASS translator could be inserted here to generate the `OmpAttribute` object with reimplement the interface.
Then the rest functions won't need too much changes.**

# Post Parsing

1. `postParingProcessing`:

For current simple testing cases, it doesn't need to be taken care of.

# OpenMP AST Construction

**PASS translator could be also inserted here to generate the ROSE OpenMP AST directly.**

1. `build_OpenMP_AST`:

Determine whether the input is C/C++ or Fortran and make proper function call.

2. `convert_OpenMP_pragma_to_AST`:

Iterate the generated `SgPragmaDeclaration` objects. Based on the directive, create corresponding `SgStatement*` object.
In this `parallel` case, `buildOmpBodyStatement` will be called.

3. `buildOmpBodyStatement`:

Create a single directive `SgOmpBodyStatement` object, in this case `SgOmpParallelStatement`.
Attach its clauses by calling `appendOmpClauses`.

4. `appendOmpClauses`:

Several clauses need special functions, such as `reduction`, `depend`, and `map`.
`parallel` clause is covered by generic `buildOmpNonReductionClause`.

5. `buildOmpNonReductionClause`:

Again multiple branches are designed for clauses with static attribute, expression, or variable list.
To simply the testing, `proc_bind (close)` is applied here.

6. `buildOmpProcBindClause`:

Attach a proper static attribute to the clause.