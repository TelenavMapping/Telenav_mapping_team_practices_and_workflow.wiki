## **Short Description**
**Turn restrictions** in intersections indicates if there's a maneuver that can't be done(ex: no right turn, no U turn etc.), or a maneuver that can be done(ex: only left turn, only straight).
## **May be used on**
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/d/d9/Mf_Relation.svg/120px-Mf_Relation.svg.png" align="left" height="48" width="48" ></a><br/> <br/>
## **Used tags**
### **Relations**
**Classic Turn Restriction**<br/>
type=restriction<br/>
restriction =* _ex: no_left_turn, only_straight_on_<br/>
**Time Based Turn Restriction**<br/>
type = restriction<br/>
restriction:conditional=* _ex: no_left_turn @ (Mo-Fr 10:00-12:00), only_straight_on @ (Mo-Fr 10:00-12:00;Sa-Su 15:00-19:00)_<br/>
**Other tags**<br/>
except=* _ex: psv, bicycle, emergency_<br/>
## **Members**
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a> **FROM**<br/> <br/> <br/>
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a> **TO**<br/> <br/> <br/>
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/2a/Mf_way.svg/120px-Mf_way.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://wiki.openstreetmap.org/w/images/thumb/2/20/Mf_node.svg/120px-Mf_node.svg.png" align="left" height="48" width="48" ></a>**VIA**<br/> <br/> <br/>
## **Signs**
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/France_road_sign_B2a.svg/32px-France_road_sign_B2a.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0f/France_road_sign_B2b.svg/32px-France_road_sign_B2b.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/MUTCD_R3-27.svg/32px-MUTCD_R3-27.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/France_road_sign_B2c.svg/32px-France_road_sign_B2c.svg.png" align="left" height="48" width="48" ></a>_**example: restriction=no_left_turn**_<br/> <br/><br/> <br/>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/France_road_sign_B21b.svg/32px-France_road_sign_B21b.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9c/France_road_sign_B21-1.svg/32px-France_road_sign_B21-1.svg.png" align="left" height="48" width="48" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/France_road_sign_B21-2.svg/32px-France_road_sign_B21-2.svg.png" align="left" height="48" width="48" ></a>_**example: restriction=only_straight_on**_<br/> <br/><br/> <br/>
<a href="url"><img src="https://imgur.com/byQ2yB6.png" align="left" height="52" width="48" ></a>_**restriction:conditional=no_left_turn @ (Mo-Fr 07:00-09:00,15:30-17:30)**_<br/> <br/><br/> <br/>
<a href="url"><img src="https://imgur.com/vrxMhlv.png" align="left" height="52" width="48" ></a>
<a href="url"><img src="https://imgur.com/ldZsasl.png" align="left" height="52" width="48" ></a>
<a href="url"><img src="https://imgur.com/5jwP1aU.png" align="left" height="52" width="48" ></a>_**example: except=bicycle**_<br/> <br/><br/> <br/>
## **Sources**
<a href="url"><img src="https://imgur.com/nzOmbtw.png" align="left" height="42" width="128" ></a>
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/Openstreetcam-logo.svg/250px-Openstreetcam-logo.svg.png" align="left" height="42" width="60" ></a>
<a href="url"><img src="https://help.mapillary.com/hc/article_attachments/115002226869/mapillary-logo-1000px-black.png" align="left" height="42" width="128" ></a><br/> <br/>
## **Specification**
* **If the restriction it's applied to a one way, don't add it because if you do it will be duplicate information.**<br/>
* **On Time Based Turn Restriction be sure you don't let any extra "spaces" in the syntax..**<br/>
## **How to add a complete turn restriction information**
<a href="http://www.youtube.com/watch?feature=player_embedded&v=9ZY0xh-ZrXA
" target="_blank"><img src="http://img.youtube.com/vi/9ZY0xh-ZrXA/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=XR5kWsL0GKQ
" target="_blank"><img src="http://img.youtube.com/vi/XR5kWsL0GKQ/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

## [Related OSM Wiki Page](https://wiki.openstreetmap.org/wiki/Relation:restriction)