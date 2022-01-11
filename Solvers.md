
# SMT
- model: `--smt-model` `--output`
- tnode: `--tuple-node-flattener`
- tsym : `--tuple-sym-flattener`
- af: `--array-flattener`

| Option | CMake | tuple | array | fp | model | af | tnode:af? | tsym:af? |
|--------|-------|-------|-------|----|-------|----|-----------|----------|
|`[--z3]`|`ENABLE_Z3` `Z3_DIR` *`OS_Z3_LIBS`* `LIBGOMP_LIB`|yes|yes|yes|bug no|bug|bug* yes|bug bug|
|`--yices`|`ENABLE_YICES` `Yices_DIR`|yes|yes|yes|no|bug|bug* yes*|bug bug|
|`--cvc` |`ENABLE_CVC4` `CVC4_DIR`|no|yes|yes|no|yes|yes yes|yes yes|
|`--bitwuzla`|`ENABLE_BITWUZLA` `Bitwuzla_DIR`|no|yes|yes|
|`--boolector`|`ENABLE_BOOLECTOR` `Boolector_DIR`|no|yes|yes|
|`--mathsat`|`ENABLE_MATHSAT` `Mathsat_DIR`|no|yes|yes|
|`--smtlib` `--smtlib-solver-prog`|*`OS_FLEX_SMTLIB_FLAGS`*|no|yes|yes|no|

- *: `Fetching array elements inside tuples currently unimplemented, returning empty expression...`

# SAT
- bitblast interface: no tuple, no array, no fp

| Option | CMake |
|--------|-------|
|*none*|*`ESBMC_ENABLE_minisat`*|
