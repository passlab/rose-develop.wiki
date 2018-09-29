ROSE team developed `/scripts/restringify` to replace the previous Perl script `stringify.pl` due to performance issue. It's used to generate `/src/roseSupport/Stringify.C` and `.h` corresponding to the latest enums.

So far it doesn't affect the development yet. Even the files aren't regenerated, `make check` under folders that `/tests/nonsmoke/functional/roseTests/astInterfaceTests`, `/tests/nonsmoke/functional/roseTests/ompLoweringTests`, and `/tests/nonsmoke/functional/CompileTests/OpenMP_tests` can be passed.
If for any reason it is needed, the compilation have to be split to two steps.

1. Compile ROSE as usual.
2. Modify `Makefile.am` located in `/src/until/` to enable `stringify-enums` and compile ROSE again.

The reason why it needs two passes of compilation is that `stringify-enums` depends on some libraries which have be to ready from the first pass of compilation.
After success compilation, the changes to `Makefile.am` above must be reverted. If not, the fresh ROSE compilation will fail.

The details of related commit is as follows.
https://github.com/rose-compiler/rose-develop/commit/eb4a29323526fb2d6165fb4459df7a1c69553461