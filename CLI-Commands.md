There are several pieces of functionality built into DVC that are independently useful. 

## Import

```
dvc import 
```

## Export 

```
dvc export 
```

## Gen 

```
# Generate models 
dvc gen models 

# Generate repos 
dvc gen repos 

# Generate schema 
dvc gen schema

# Generate models, repos and schema
dvc gen all 
```

## Compare 

```
# Compare local schema with remote schema, local as authority
dvc compare 

# Compare local schema with remote schema, remote as authority
dvc compare -r 
dvc compare --reverse 

# Write output of comparison to a file 
dts compare write path/to/changeset.sql

# Apply comparison directly to non-authority database 
dts compare apply 
```

1. Database Schema Representation 
2. Database Comparison & Changeset generation 
3. Schema Driven Code Generation 