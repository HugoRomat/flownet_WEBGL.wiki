**ParticleVis** (**ParticleVis.js**) is a JavaScript library for visualizing data using particles flow. 


## Resources

* [Introduction](https://bl.ocks.org/HugoRomat/9faed3512f1aef981cd178b5a30754bc)
* [First Network](/HugoRomat/flow_network/wiki/First-Network)
* [Introduction](https://bl.ocks.org/HugoRomat/9faed3512f1aef981cd178b5a30754bc)
* [Introduction](https://bl.ocks.org/HugoRomat/9faed3512f1aef981cd178b5a30754bc)

## Principle

With this library, you could be able to construct network visualisation with animated particles.
You could match the attribute of your network on the attributes of your particles. 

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

## Nodes

```javascript
.nodes_mapping("color", "blue")
.nodes_mapping("label", function(d, i) {return d.city;})
.nodes_mapping("size",  function(d, i) {return d.id;})
.nodes_mapping("x", function(d, i) {return d.lat;})
.nodes_mapping("y", function(d, i) {return d.long; })
```

## Links
```javascript
.links_mapping("color", "white")
.links_mapping("size", 3)
```

## Particles

```javascript
.particle_mapping("wiggling",5)
.particle_mapping("color", function(d, i) {return color_scale(d.speed); })
.particle_mapping("size", function(d, i) {return d.speed * 10; })
.particle_mapping("frequency_pattern", function(d, i) {return d.frequency_pattern; })
.particle_mapping("temporal_distribution", function(d, i) {return d.temporal; })
.particle_mapping("velocity", function(d, i) {return d.speed; })
```