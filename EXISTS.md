# EXISTS condition

## Description
The `EXISTS` condition in SQL is used to check whether the result of a correlated nested query is empty or not. The result of `EXISTS` is a boolean value, true or false. If the subquery is empty, the result is `EXISTS` will be false, otherwise it will be true.

## Syntax
```
SELECT column(s)
FROM table
WHERE EXISTS (
    SELECT *
    FROM table
    WHERE condition
);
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

Let's say we want to find all of the cities in which a product that costs less than $100 is made. That is, there exists at least one product that is manufactured in the city that costs less than $100.

We can use a correlated subquery using `EXISTS` in the `WHERE` clause to accomplish this.
```
SELECT DISTINCT company.city
FROM company
WHERE EXISTS (
    SELECT *
    FROM product
    WHERE product.manufacturer = company.cname
    AND price < 100
);
```

In the above query, the subquery will return a non-empty set of tuples if any of the prices for a given manufacturer are < $100, and an empty set if that is not true. Therefore, the city will appear in the result set only if the subquery is non-empty.

While this query returns the correct result, it is inefficient because it contains a dependant subquery. This query can be un-nested using joins as follows.
```
SELECT DISTINCT company.city
FROM company
JOIN product on product.manufacturer = company.cname
WHERE product.price < 100;
```

We may also want to find cities with companies that make **<u>only</u>** products with a price < 100. We can accomplish this by negating `EXISTS` with `NOT EXISTS` as follows.
```
SELECT DISTINCT company.cname
FROM company
WHERE NOT EXISTS (
    SELECT *
    FROM products
    WHERE products.manufacturer = company.cname
      AND product.price >= 100
);
```