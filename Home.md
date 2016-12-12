**Sparkiz** (**Sparkiz.js**) is a JavaScript library for visualizing data using particles flow. 


## Resources


* [Introduction](https://bl.ocks.org/HugoRomat/9faed3512f1aef981cd178b5a30754bc)
* [First Network](/HugoRomat/Sparkiz/wiki/First-Network)
* [Gallery](/HugoRomat/Sparkiz/wiki/Gallery)

## Principle

With this library, you could be able to construct network visualisation with animated particles.
You could match the attribute of your network on the attributes of your particles.

You could also change the attribute of links and nodes.

## Attributes

Listed attributes that you could control on particles :
* Speed
* Size
* Color
* Frequency of apparition
* Temporal distribution
* Form
* Opacity
* Wiggling

## Creating Graph

First of all, you need to create a container in your html : 
```html
<div id="visFrame"></div>

```

To create a graph, you need to load your data with any tools you want.
Personally, I have used d3.js and networkcube.

```javascript
d3.json("data.json", function(json) {
});
```


To create the visualisation (element to append the visualization, width and height of the canvas, background of canvas) and attach it to an element of the page.
```javascript
var app = Sparkiz.force("#visFrame", 800,500,"#a6cee3")
```

It takes your nodes and links to compute the network. 
 ```javascript
var app = Sparkiz.force("#visFrame", 800,500,"#a6cee3")
             .nodes(json.nodes)
             .links(json.links)
```

It creates all links and nodes in the page
 ```javascript
var app = Sparkiz.force("#visFrame", 800,500,"#a6cee3")
             .nodes(json.nodes)
             .links(json.links)
             .create()

```
At the end of your script, you need to "start" the network. 
And it will take in count of all you changes you have made on links, nodes and particles.
```javascript
.start(1000);
```
## Nodes

```javascript
.nodes_mapping("color", "blue")
.nodes_mapping("label", function(d, i) {return d.city;})
.nodes_mapping("size",  function(d, i) {return d.id;})
.nodes_mapping("x", function(d, i) {return d.lat;})
.nodes_mapping("y", function(d, i) {return d.long; })
.nodes_mapping("image", function(d, i) {return "images/" + d.label + ".jpg"; })
```

## Links
```javascript
.links_mapping("color", "white")
.links_mapping("size", 3)
```
## Roads

```javascript
.roads_mapping("opacity", 1)
.roads_mapping("color", "#66c2a5")
```

## Particles

```javascript
.particle_mapping("wiggling",5)
.particle_mapping("color", function(d, i) {return color_scale(d.speed); })
.particle_mapping("size", function(d, i) {return d.speed * 10; })
.particle_mapping("frequency_pattern", function(d, i) {return d.frequency_pattern; })
.particle_mapping("temporal_distribution", function(d, i) {return d.temporal; })
.particle_mapping("spatial_distribution", function(d, i) {return d.spatial; })
.particle_mapping("velocity", function(d, i) {return d.speed; })
.particle_mapping("texture", "images/rectangle_texture.png")
```

### Frequency

This measure determine the frequency when every cycle of particle is launch. 
It is in Seconds.

### Temporal Distribution

This measure determine the delay with which the particule will be send.
You have to enter an Array (```freq = [0.0,0.25,0.5,0.75]``` ) where every number correspond to a particule in every cycle. 

**Example** : If you chose a frequency of 2s. 
Basically, it will be ```freq * 0.2 = [0.0,0.25,0.5,0.75] * 0.2 ```

The temporal distribution of ```freq ``` will be [0sec, 0.5sec, 1sec, 1.5sec].

### Velocity

Velocity correspond to how many times take a particles to travel along the edge ? 
The initial velocity is 60px/s.
If you had a velocity of 2. It's really a velocity of ```60px/s * 2 = 120px/s```


Another feature is that you could have gates along the link. A gate change the properties of the particule (size, color, ...) 

Basically, we have defined 10 gates per edges, spaced with equal distance. 
In order to change the color/size on the gate 0 : 
```javascript
.particle_mapping("color_0", 'blue')
.particle_mapping("size_0", 0)
```
More generally :
```javascript
.particle_mapping("color_n", 'blue')
.particle_mapping("size_n", 10)
```
Where n is the gate number, so from 0 to 10.

## Interaction

Interactions with the network is possible : 
* Pan
* Zoom
* Play - Stop Animation

To enable interaction, just add what you want to do : 

```javascript
.zoom(true)
```
To add buttons to control the animation : 
```javascript
.controls(true)
```


Interactions with the link and nodes are possible : 
* Drag & Drop
* Click on node
* Click on link


//////// DOESN'T WORK RIGHT NOW ////////////
To enable interaction, just add what you want to do : 

```javascript
.nodes("click",function(d, i) {return ; })
.nodes("hover",function(d, i) {return ; })
.nodes("dragdrop", function(d, i) {return ; }))

.links("click",function(d, i) {return ; })
.links("hover",function(d, i) {return ; })
```