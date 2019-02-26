## **Short Description**
A roundabout is a road junction where the traffic goes around a non-traversable island (or a void in case of elevated roads) in the middle, and the traffic in the roundabout has right of way. Roundabouts can have any size from tiny to huge with several lanes.
## **May be used on**
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/20/Mf_node.svg/120px-Mf_node.svg.png" align="left" height="48" width="48" ></a><br/><br/>
## **Used tags**
### **Nodes or ways**
`highway`=* 
* It should be the same as the connecting roads. If there are several roads of different importance connecting to the roundabout, the one with the highest ranking should be used for the highway tag.

`junction`=`roundabout`<br/>

_`oneway`=`yes`_
* It is implied. Though it is not wrong to add it explicitly, it is not needed.

_`name`=*_
* Should only be used if the junction itself is named independently and differently from the roads crossing it.
## **US Signs**
<a href="url"><img src="https://imgur.com/SbbgF4t.png" align="left" height="48" width="172" ></a>_*example:junction=roundabout*_<br/><br/>
## **Sources**
<a href="url"><img src="https://imgur.com/ZL403cD.png" align="left" height="72" width="256" ></a>
<a href="url"><img src="https://imgur.com/4PHW9l8.png" align="left" height="72" width="172" ></a><br/><br/>
## **How to add a roundabout**
<a href="https://youtu.be/IAgAqhpOlF8" target="_blank"><img src="http://img.youtube.com/vi/IAgAqhpOlF8/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>

* Add 3 points around the roundabout approximately in the middle of the street, select them and press `Shift`+`O` to create a circle.

* Check the neighboring ways to verify the road classification and add the same highway tag the roundabout.

* Add the `junction`=`roundabout` tag on the created circle.

* Update the geometry of the roads crossing the roundabout and intersect them with the roundabout in separate nodes, thus routing apps can safely recognize that a section of the roundabout has to be driven through.

* If it is the case, also check if there are relations passing thru the roundabout and update them accordingly. This way, you make sure that there are no relation gaps.

## [Related OSM Wiki Page](https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout)