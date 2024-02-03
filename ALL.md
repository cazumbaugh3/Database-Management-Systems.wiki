# ALL
The `ALL` operator allows you to perform a comparison between a single column and a range of values. The `ALL` operator returns a boolean as a result. If <i>all</i> of the subquery values meet the condition, it will return true, otherwise it will return false.

## Syntax
```
SELECT column(s)
FROM table
WHERE column operator ALL (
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

We may wish to retrieve the cities which make products that are all > $100. We can use the `ALL` operator and a correlated subquery to achieve this.

```
SELECT DISTINCT company.city
FROM company
WHERE 100 < ALL (
    SELECT product.price
    FROM product
    WHERE product.manufacturer = company.cname
);
```

The above query will return all cities where the products manufacturered by a given company are all > 100. 