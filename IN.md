# IN operator
The `IN` operator allows us to test the existence of a given value in a list of values. The inverse can be achieved by using `NOT IN`. It should be noted that duplicate values will be returned unless removed using `DISTINCT`.

## Syntax
```
SELECT column(s)
FROM table
WHERE column IN (list_of_values);
```

## Example
Consider the following tables, product and company.

**product:**
| pname | price | manufacturer |
| ----- | ----- | ------------ |
| Gizmo | 29 | GizmoWorks |
| Powergizmo | 129 | GizmoWorks |
| SingleTouch | 50 | Canon |
| Multitouch | 203 | Hitachi |

**company:**
| cname | city |
 | ---- | ---- |
| GizmoWorks | New York |
| Canon | | Osaka |
| Hitachi | Tokyo |

Find all cities that make <u>some</u> products with a price < 100.

```
SELECT DISTINCT company.city
FROM company
WHERE company.cname IN (
    SELECT product.manufacturer
    FROM product
    WHERE product.price < 100
);
```
The above query will, for each tuple in the company table, check to see if the company `cname` appears in the subquery. If it is, the company city will be returned. The subquery will return all all manufacturers which sell a product < 100.

While this subquery is not a dependant or correlated subquery, it can be more elegantly written using joins.
```
SELECT DISTINCT company.city
FROM company
JOIN product on product.manufacturer = company.cname
WHERE product.price < 100;
```

If desired, the list can be hard-coded for the `IN` operator. For example, find all products manufacturered by GizmoWorks or Canon.
```
SELECT pname
FROM product
WHERE manufacturer IN ('GizmoWorks', 'Canon');
```

We may also want to find all cities in which **<U>all</U>** of the products manufactured there for a given manufacturer have a price < 100. This can be accomplished by using `NOT IN` with a subquery.
```
SELECT company.city
FROM company
WHERE company.cname NOT IN (
    SELECT product.manufacturer
    FROM product
    WHERE product.price >= 100
);
```

In the above example, the subquery will return all manufacturers which have at least one product with a price >= 100. The query will then check if the company `cname` is not in the list, and return it. That is, none of the products manufacturered by that company have a price >= 100. 