London Tube Train
=================

![Screenshot](./tube.jpg)

 - Design & models by Sam Hogan
 - Configuration by James Hogan

This is a schematic based train. You will need to copy the schematics found in
`srv/schematics/` (specifically the ones starting `hoganfam_tc_tube_`) into
your `plugins/WorldEdit/schematics/` folder.

The carriage schematics use concrete stair blocks which are only available in
Minecraft 26.3 and may not work with older server versions, but older clients
(with ViaBackwards) will safely fall back to similar blocks.


Features
--------

 - Five carriage self-driving tube train
 - Animated doors
 - Full sound effects


Variants
--------

This train comes in the following variants:

Train ID       | Description                          | Screenshot
---------------|-------------------------------------|------------
`tube`         | Generic deep-level London tube train | [![tube](./tube_thumb.jpg)](./tube.jpg)


Stations
--------

The door open and close animations take about 15 seconds, so a station stop
should be about that time.

Therefore the recommended [station
sign](https://wiki.traincarts.net/p/TrainCarts/Signs/Station) would look
something like this:
```
[+train]
station 1.3m/ss
15
continue
```

[Animate signs](https://wiki.traincarts.net/p/TrainCarts/Signs/Animate)
placed under the front wheels of the train when stopped at a station activate
about 2 seconds prior to the train stopping, so the recommended sign text
placed at the platform side of the rail would look something like this at the
right end of a platform:
```
[+train:left]
animate reset
doors_r
1.0 2.0
```

or this at the left end of a platform:
```
[+train:right]
animate reset
doors_l
1.0 2.0
```

[Effect signs](https://wiki.traincarts.net/p/TrainCarts/Signs/Effect)
placed in the same place as the door animation signs can be used to trigger
door opening and closing sound effects, for example:
```
[+train:right]
effect
doors
```

You may need to stop the previous door effect as the train enters the platform,
for example in the same place as the station sign:
```
[+train]
effect stop
doors
```
