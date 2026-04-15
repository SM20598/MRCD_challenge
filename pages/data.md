# Data

Our benchmark challenge includes 8 sequences in total, each featuring distinct challenges for outdoor SLAM navigation.

| Sequence | Duraiton | Path | Weather | Characteristics
|---|---|---|---|---|
| Alley Fast | 165 s | 202 m | Sunny | One-way route, bright, large height difference, tall buildings, small corridor part |
| Alley Loop | 980 s | 787 m | Sunny | Loop, bright, large height difference, tall buildings, driving speed up to 6 km/h |
| Grove Clockwise | 299 s | 243 m | Rainy | Wet and reflective underground, a lot of vegetation (bushes, trees), pond, less
clear geometric features |
| Grove Counterclockwise | 310 s | 250 m | Rainy | Wet and reflective underground, a lot of vegetation (bushes, trees), pond, less
clear geometric features |
| Town Clockwise | 584 s | 471 m | Sunny | Tall Buildings, pedestrians, bright sun light, small corridor part, cobble stone
parts, large height differences |
| Town Counterclockwise | 591 s | 474 m | Sunny | Tall Buildings, pedestrians, bright sun light, small corridor part, cobble stone
parts, large height differences |
| Town Courtyard | 245 s | 200 m | Overcast | Tall Buildings, pedestrians, slalom parcours, trees, driving near small obstacles |
| Town Trees | 338 s | 268 m | Overcast | Mostly very uneven underground (cobblestones, gravel), slalom through big trees |

The data is present as a continuous spline format and evaluated using `evo` package.

You can download MRCD at https://sm20598.github.io/MRCD/download/.