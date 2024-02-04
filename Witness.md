# Witness queries

## Example
Consider the following tables

**product:**
| pid | pname | price | sid |
| --- | ----- | ----- | --- |
| 1 | Powergizmo | 248 | 1 |
| 2 | SingleTouch | 149 | 1 |
| 3 | MultiTouch | 203 | 2 |
| 4 | Incrediblegizmo | 248 | 1 |
| 5 | Doublepowergizmo | 556 | 2 |

**store:**
| sid | sname |
| --- | ----- |
| 1 | Electronics Store |
| 2 | University Store |

Let's say we want to find the most expensive item(s) sold at each store. We can use the following query.
```
SELECT store.sname, product.pname
FROM store
JOIN product ON product.sid = store.sid
WHERE product.price >= ALL (
    SELECT p.price
    FROM product p
    WHERE store.sid = p.sid
);
```
| sname | pname |
| ----- | ----- |
| Electronics Store | Powergizmo |
| Electronics Store | Incrediblegizmo |
| University Store | Doublepowergizmo |

We can achieve the same result by using the [[MAX()|MAX]] function.
```
SELECT store.sname, product.pname
FROM store
JOIN product ON product.sid = store.sid
WHERE product.price = (
    SELECT MAX(p.price)
    FROM product p
    WHERE p.sid = store.sid
);
```
| sname | pname |
| ----- | ----- |
| Electronics Store | Powergizmo |
| Electronics Store | Incrediblegizmo |
| University Store | Doublepowergizmo |