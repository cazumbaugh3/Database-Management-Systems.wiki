# ANY
The `ANY` operator allows you to perform a comparison between a single column and a range of other values. It returns a boolean as a result, and will return true if <i>any</i> of the subquery values meet the condition. Otherwise it will return false.

## Syntax
```
SELECT column(s)
FROM table
WHERE column operator ANY (
    SELECT column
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

We may wish to find all cities that make <u>some</u> products with price < 100. We can use `ANY` to check if at least one of the prices is < 100.

```
SELECT DISTINCT company.city
FROM company
WHERE 100 > ANY (
    SELECT product.price
    FROM product
    WHERE product.manufacturer = company.cname
);
```

The above query contains a dependant (correlated) subquery and is therefore inefficient. The query can be un-nested using joins as follows.
```
SELECT DISTINCT company.city
FROM company
JOIN product ON product.manufacturer = company.cname
WHERE price < 100;
```