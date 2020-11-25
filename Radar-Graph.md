# Radar Graphs
A radar graph is a visually intriguing way to display several different qualities or affinities.

You might use these to show a country's foreign policy leaning, military doctrine, or a party's appeal to different demographics.

For example, 538 used them to describe the 2020 Democratic presidential candidates:

![Some radar graphs from 538](https://i.imgur.com/DRtacsm.png)

Using the radar graph code from this repo, you can implement your own radar graphs. Code is included for 5-pointed, 6-pointed, 7-pointed
graphs, however the code is easy enough to modify to allow for more or fewer. Graphs can be any size or any color.

## Ingame Example
![An example radar graph](https://i.imgur.com/sKTdZ4d.gif)

Here you can see a radar graph in action, with randomized values.

## Implementing a Radar Graph

In order to add a radar graph to your custom GUI, you will need five components:

1. `.shader` Shaderfiles (provided by this repo)
2. Graphical assets in a `.gfx` file (one per shaderfile, this means 5 on a 5-pointed graph or 7 on a 7-pointed graph)
3. Radar graph progressbar `iconTypes` in a `.gui` file (one per shaderfile)
4. Code to set progressbar `frames` in a scripted GUI `.txt` file
5. Code to compute the progressbar `frames` either in the scripted GUI or a scripted effect




