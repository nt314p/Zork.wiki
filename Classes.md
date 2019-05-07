## Item 
Every item (ha!) used the game is-an Item.
Items have a name, weight, and a HashMap of descriptions.
Why a HashMap?
A HashMap is used to store the descriptions because items can have multiple descriptions, not just one.
Read more on HashMaps [here](https://www.w3schools.com/java/java_hashmap.asp).

# Map Related

Zork must be played on a map, which holds certain map components such as rooms, items, characters, etc. Our game is played on a 3D grid. This conveniently allows for the use of a coordinate system to access the places, rooms, and other things inside our map. Due to the complexity of Zork maps, multiple maps can be created to provide a modular approach to map making. However, with multiple maps, we can no longer reference a place inside a map using its coordinates (x, y, z) alone. This requires the creation of a new class, namely a Location.

## Location
A location has two components, a

## Map
To represent our map, we used a 3D array of Places. To access the 

## Place
Place is a subclass of Item. Places have a new property, a Location. This lo