### Variable Declarations & Assignments

Variable Declarations and Assignments are developed as per specifications of the language Source §3. 

In Source §3, variables are declared as in:

`let my_variable = x * 4;`

The scope of names declared with let is the same as the scope of names declared with const: the closest surrounding block. The difference is that variables can be used in assignment statements.

Variables can be assigned to as in:
```
let x = 1;
display(x); // x is still 1
x = x + 1;
diplay(x);  // now x is 2
```

Verification is handled by the frontend-estree - where we decide ir local locations, need for placement on the heap, detect duplicate variables etc, and done by checking the `kind` of VariableDeclaration node. If it is assigned to a const, we add the variable name into a HashSet which keeps track of const variables in each scope. 

The next time the variable is encountered in an expression statement, we validate it by checking if it is in the set. If so, we throw an `AssignmentToConstantError`.

```
try_coalesce_id_target(var_ctx, &*assign_expr.left, depth, start_idx, filename);
        if const_vars.contains(es_id.name.as_str()) {
            return Err(CompileMessage::new_error(
                loc.into_sl(filename).to_owned(),
                ParseProgramError::AssignmentToConstantError(es_id.name.as_str().to_owned()),
            ));
        }
```


