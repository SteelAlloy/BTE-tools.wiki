### help

```sh
/cs help
```

![](images/list.png)

Lists all available commands.



### tpll

```sh
/cs tpll <latitude> <longitude> [altitude]
```

![](images/tpll.png)

Classic tpll command that also accepts `degrees minutes seconds`
This modified version will take you to the highest block even if you've build already.
You don't need to remove the comma if there is one when you copy the coordinates.

Examples :

```
/cs tpll 47.58523 6.89725
/cs tpll 47.58523, 6.89725, 370
/cs tpll 47°35'6.32"N 6°53'50.06"E
/cs tpll 47°35'6.32"N, 6°53'50.06"E, 370
```
