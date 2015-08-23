# 1) Add the framework in the HTML page   
The first step to use the framework is to add these line into the head:   
`<link rel="stylesheet" type="text/css" href="MUI-FRW/Style/style.css">`    
`<meta name="viewport" content="width=device-width"/>`   
The first will import the CSS, the second will enable the responsive design on smartphones.

# 2) Create your tiles   
When you correctly added the framework, you can now use the tile system.   

There are 2 types of tile:
* tile: standard square tile
* row: rectangle 2*1

There are 3 sizes of tile:   
* bg-tile: big tile
* md-tile: Half of bg-tile
* sm-tile: Half of md-tile

There are 2 sizes of row tile:
* md-row: bg-tile in width and md-tile in height
* sm-row: md-tile in width and sm-tile in height

There are 5 tile colors:
* blue-tile
* red-tile
* green-tile
* yellow-tile
* purple-tile   
The meaning of these classes is obvious: change the color of the tile by the color named in the first part the the class.

Example of code:
`<div class="md-tile green-tile">`   
`	<h1>Hello</h1>`   
`	<p>It's cool here</p>`   
`</div>`   
It creates a middle sized green tile.