# `NULL`

In SQL, `NULL` represents the absence of a value, and can appear in place of a value in all attributes that are not declared to be `NOT NULL`, or are a primary key. A `NULL` value can mean many things including the value does not exist, the value is not applicable, the value exists but is not known, or the value is withheld. The schema specifies for each attribute whether it can be null (nullable attribute) or not. Because `NULL` is not a value (it means nothingness), any operation performed on `NULL` is `NULL`. 

For example, if `x` is `NULL`, then `4 * (3 - x) / 7` is also `NULL`.

Because `NULL` is not a value, queries can **not** check if a value is equivalent (or not equivalent) to it. For example, `WHERE column = NULL` is not valid. Instead, we must check if the value is null through the following:

`WHERE column IS NULL` or `WHERE column IS NOT NULL`

Because SQL will only return tuples that yield true in the result set, tuples containing `NULL` in an attribute that is being filtered on will be omitted. 

## Examples
Consider the following table:

**person:**
| pid | pname | age | weight |
| --- | ----- | --- | ------ |
| 1 | Paul | 23 | 150 |
| 2 | Dana | 27 | 125 |
| 3 | Alex | 53 | 170 |
| 4 | Tom | NULL | 190 |
| 5 | Mary | 24 | 140 |

Consider the following query, which returns all people from `person` who are under 25 years old or greater than 190 lbs.
```
SELECT *
FROM person
WHERE (age < 25) OR
      (weight > 180);
```
| pid | pname | age | weight |
| --- | ----- | --- | ------ |
| 1 | Paul | 23 | 150 |
| 4 | Tom | NULL | 190 |
| 5 | Mary | 24 | 140 |

While Tom has a `NULL` age, his weight is > 180, so the condition is true for his tuple.

However, consider the below query, which would be expected to return all of the rows in the table because the `WHERE` clause is always true.
```
SELECT *
FROM person
WHERE age < 25 OR age >= 25;
```
| pid | pname | age | weight |
| --- | ----- | --- | ------ |
| 1 | Paul | 23 | 150 |
| 2 | Dana | 27 | 125 |
| 3 | Alex | 53 | 170 |
| 5 | Mary | 24 | 140 |

In this case, Tom is not in the result set. Because his age is `NULL`, the condition in the `WHERE` clause can never be true for him, and thus is is not in the result set. For Tom to be in the result set, an additional condition must be added.
```
SELECT *
FROM person
WHERE age < 25 OR age >= 25 OR age IS NULL;
```
| pid | pname | age | weight |
| --- | ----- | --- | ------ |
| 1 | Paul | 23 | 150 |
| 2 | Dana | 27 | 125 |
| 3 | Alex | 53 | 170 |
| 4 | Tom | NULL | 190 |
| 5 | Mary | 24 | 140 |