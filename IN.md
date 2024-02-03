# IN operator
The `IN` operator allows us to test the existence of a given value in a list of values. The inverse can be achieved by using `NOT IN`. It should be noted that duplicate values will be returned unless removed using `DISTINCT`.

## Syntax
```
SELECT column(s)
FROM table
WHERE column IN (list_of_values);
```

## Example

