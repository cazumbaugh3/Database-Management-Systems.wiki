# `NULL`

In SQL, `NULL` represents the absence of a value, and can appear in place of a value in all attributes that are not declared to be `NOT NULL`, or are a primary key. A `NULL` value can mean many things including the value does not exist, the value is not applicable, the value exists but is not known, or the value is withheld. The schema specifies for each attribute whether it can be null (nullable attribute) or not. Because `NULL` is not a value (it means nothingness), any operation performed on `NULL` is `NULL`. 

For example, if `x` is `NULL`, the `4 * (3 - x) / 7` is also `NULL`.

Because `NULL` is not a value, queries can **not** check if a value is equivalent (or not equivalent) to it. For example, `WHERE column = NULL` is not valid. Instead, we must check if the value is null through the following:

`WHERE column IS NULL` or `WHERE column IS NOT NULL`

Because SQL will only return tuples that yield true in the result set, tuples containing `NULL` in an attribute that is being filtered on will be omitted. 