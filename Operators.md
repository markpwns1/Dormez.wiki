All the standard operators (except bit manipulation) exist in Dormez.

In Dormez, assignment returns a value, so things like this are possible:
```
x = y = z = 5;
```
All their values will be `5`.

The `?` operator also exists in Dormez. Refer to the following example:
```
declare x = anyBoolean? 5 else 6;
```
If `anyBoolean` were true, x would be assigned to 5, otherwise it would be assigned to 6.