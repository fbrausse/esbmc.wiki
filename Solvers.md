
# SMT
- tnode: `--tuple-node-flattener`
- tsym : `--tuple-sym-flattener`
- model: `--smt-model` `--output`

| Option | CMake | tuple | array | fp | tnode | tsym | model |
|--------|-------|-------|-------|----|-------|------|-------|
|`[--z3]`|`ENABLE_Z3` `Z3_DIR` *`OS_Z3_LIBS`* `LIBGOMP_LIB`|yes|yes|yes|bug|bug|yes|
|`--yices`|`ENABLE_YICES` `Yices_DIR`|yes|yes|yes|
|`--cvc` |`ENABLE_CVC4` `CVC4_DIR`|no|yes|yes|
|`--bitwuzla`|`ENABLE_BITWUZLA` `Bitwuzla_DIR`|no|yes|yes|
|`--boolector`|`ENABLE_BOOLECTOR` `Boolector_DIR`|no|yes|yes|
|`--mathsat`|`ENABLE_MATHSAT` `Mathsat_DIR`|no|yes|yes|
|`--smtlib` `--smtlib-solver-prog`|*`OS_FLEX_SMTLIB_FLAGS`*|no|yes|yes|||no|

# SAT
- bitblast interface: no tuple, no array, no fp

| Option | CMake |
|--------|-------|
|*none*|*`ESBMC_ENABLE_minisat`*|
