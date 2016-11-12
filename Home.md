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
.nodes_mapping("x", function(d, i) {return proj([d.long,d.lat])[0];})
.nodes_mapping("y", function(d, i) {return proj([d.long,d.lat])[1]; })
```


## Links


## Particles
