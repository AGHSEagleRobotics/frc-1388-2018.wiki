Here are the commands we support in the 2018 Autonomous scripting language:

| Command | Values              | Description                                                                            |
| ------- |:-------------------:| :--------------------------------------------------------------------------------------|
| drived  | float               | distance float value in inches. positive is forwards. negative is backwards            |
| drivet  | integer             | time value in seconds.  positive is seconds forwards. negative is seconds backwards    |
| turna   | integer             | angle in degrees. positive is clockwise. negative is anticlockwise                     |
| turnt   | integer             | time value in seconds. positive is clockwise. negative is seconds anticlockwise        |
| ele     | bottom/switch/scale | set the elevator to bottom, switch height, or scale height                             |
| block   | in/out              | in runs the intake in to get a block, out runs the intake out to place/output a block  |                                                              |
<br>

### example #1:
```
drived 100.5
turna 90
ele switch
block out
```

### example #2:
```
drivet 3
turnt -3
drivet 1
ele switch
block out
drived -10.5
```