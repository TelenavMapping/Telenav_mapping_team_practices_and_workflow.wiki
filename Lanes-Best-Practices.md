## **Short Description**
The `lanes` key should be used to specify the total number of marked lanes of a road.
## **May be used on**
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a>
<br/><br/>
## **Used tags**
### **Ways**
`lanes`
* Total number of traffic lanes

`lanes:forward`, `lanes:backward`
* Total number of traffic lanes in each direction of travel
* `forward` means the direction of the traffic goes in the same direction as the way is drawn (digitized)
* `backward` means the direction of traffic goes in the opposite direction as the way is drawn (digitized)

`turn:lanes`<br/>
* Indicates direction of the turn markings for individual lanes

`turn:lanes:forward`, `turn:lanes:backward`
* Indicates the direction of the turn markings in each direction of travel
* `forward` means the direction of the traffic goes in the same direction as the way is drawn (digitized)
* `backward` means the direction of traffic goes in the opposite direction as the way is drawn (digitized)

## **Short Description**
The `lanes` key should be used to specify the total number of marked lanes of a road.
## **May be used on**
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a>
<br/><br/>
## **Used tags**
### **Ways**
`lanes`
* Total number of traffic lanes

`lanes:forward`, `lanes:backward`
* Total number of traffic lanes in each direction of travel
* `forward` means the direction of the traffic goes in the same direction as the way is drawn (digitized)
* `backward` means the direction of traffic goes in the opposite direction as the way is drawn (digitized)

`turn:lanes`<br/>
* Indicates direction of the turn markings for individual lanes

`turn:lanes:forward`, `turn:lanes:backward`
* Indicates the direction of the turn markings in each direction of travel
* `forward` means the direction of the traffic goes in the same direction as the way is drawn (digitized)
* `backward` means the direction of traffic goes in the opposite direction as the way is drawn (digitized)
## **Sources**
<a href="url"><img src="https://imgur.com/ZL403cD.png" align="left" height="72" width="256" ></a>
<a href="url"><img src="https://imgur.com/4PHW9l8.png" align="left" height="72" width="172" ></a><br/><br/>
## **How to add lanes and turn lanes**
Before you start, make sure to install the _**turnlanes-tagging**_ plugin and the _**Lane and road attributes**_ map paint style in JOSM. They help a lot!
### Unidirectional roads
<a href="https://youtu.be/c5XteK9vG6Q" target="_blank"><img src="http://img.youtube.com/vi/c5XteK9vG6Q/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>

* Split the way where the number of lanes change
* Check the aerial imagery to make sure you enter the correct number of lanes
* Open the _**turnlanes-tagging plugin**_
* Select _Unidirectional road_, enter the number of lanes and mark the direction for each lane
* _**Be careful! Lane numbering starts with 1, from the middle of the road, to its edge**_
* Finally, to double check that your updates are correct, activate the _**Lane and road attributes**_ map paint style and verify if the markings on the road are similar to the symbols in the paint style.

### Bidirectional roads
<a href="https://youtu.be/Ph6L6-lDDtU" target="_blank"><img src="http://img.youtube.com/vi/Ph6L6-lDDtU/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>

* Split the way where the number of lanes change
* Check the aerial imagery to make sure you enter the correct number of lanes
* Open the _**turnlanes-tagging plugin**_
* Select _Bidirectional road_, enter the number of lanes and mark the direction for each lane and each travel direction
* _**Be careful! Lane numbering starts with 1, from the middle of the road, to its edge**_
* Finally, to double check that your updates are correct, activate the _**Lane and road attributes**_ map paint style and verify if the markings on the road are similar to the symbols in the paint style.

## [Related OSM Wiki Page](https://wiki.openstreetmap.org/wiki/Lanes)
