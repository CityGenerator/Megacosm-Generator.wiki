The scope of this discussion is to define what information is needed to create a city, what can be extrapolated, and in which order elements should be created.

# Available Data
The following data is available to the map generation:
* Population
* Size Category
* Population Density
* area (population/density)
* special locations
* business list
* number of main roads

# Order of Creation
The following city details, from most important to least important:
* Major Geographic features (Bodies of water, Chasms, Cliffs)
* waterways
* Regional Roads
* City Limit (dashed outline)
* major landmarks (markets, castles, etc)
* defenses (walls, towers, pits, etc)
* City Streets
* districts
* Buildings
* Minor Roads

## Major Geographic Features
Some features exist before the city was built, and prevent the building of structures. Before the city is drawn, these need to be laid out on the map first and be excludes from any other element placement.

## Waterways
The main difference between Waterways and Major geographic features is the ability for roads to cross waterways.

## Regional Roads
Regional roads provide the arteries of travel between cities. They often lead to markets or pass straight through uninterrupted. Where the roads meet are important points within the city, and buildings will grow outward from those points. The City Limits should encompass all regional crossroads.

## City Limits
City limits outline the rough size of a city by creating a somewhat arbitrary boundary. With the exceptions of geographical features and roads, most of the city will reside within the boundary. Factors to consider:
* Population size*population density = total area
* Should avoid major geographic features
* Regional Crossroads should happen within city limits

## Major Landmarks
Landmarks within the city, such as castles, wizard towers, arenas, markets, parks, etc. These will be central points that City Streets will run towards.

## Defenses
Defenses include walls, guard towers, killing fields, moats and the like. These should surround major landmarks and most (if not all) crossroads.

## City Streets
City Streets are the secondary roads within a city that rarely leave the city limits. These, in addition to Regional Roads and City walls will form most of the boundaries of Districts.

## Districts.
groupings of adjacent blocks created by Regional Roads, City Walls and City Streets.