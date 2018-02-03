Here are the commands we support in the 2018 Autonomous scripting language:

drived <distance float value in inches. positive is forwards. negative is backwards>
drivet <time integer value in seconds.  positive is seconds forwards. negative is seconds backwards>
turna <angle integer in degrees. positive is clockwise. negative is anticlockwise>
turnt <time integer value in seconds. positive seconds is clockwise. negative is seconds anticlockwise>
ele <bottom/switch/scale>
fork <open/close>

example #1:

drived 100.5
turna 90
ele switch
fork open

example #2

drivet 3
turnt -3
drivet 1
ele switch
fork open
drived -10.5
