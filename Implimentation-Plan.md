1. First, you will need to parse the CSV data and store it in a data structure that is easy to work with. You can use the pandas library to read the CSV file and store it in a DataFrame.
2. The algorithm starts by generating the outer shape of the house based on the building aspect ratio. You can use the random module to generate a random aspect ratio, and then use the numpy library to create the outer shape of the house based on the aspect ratio.
3. Next, the algorithm generates the rooms inside the house. You can use the data from the CSV file to create the rooms. For each room, you will need to generate its dimensions (width and depth) randomly based on the min and max values provided in the CSV file.
4. Once you have generated the rooms, you will need to place them inside the house. You can use the Squarified Treemap algorithm to divide the space inside the house into smaller regions with predefined area.
5. After placing the rooms, the algorithm places the corridors connecting the rooms to the living room. You can use a graph-based approach to find the shortest path between the rooms and the living room.
6. Once the corridors are placed, the algorithm places the doors and windows in the floor plan. You can use the data from the CSV file to determine where to place the doors and windows, and then use the random module to randomly place them.
7. Finally, you can use the data from the CSV file to add objects, light sources, and activities to the rooms.

# 2 Pseudo Code Sample
```py
from processing import *

# Create a list of corridor rooms
corridor_rooms = ["Living_Room", "Bedroom", "Master_Bedroom"]

# Create an empty graph
graph = {}

# Iterate through the list of rooms in the CSV file
for room in rooms_csv:
    # If the room is a corridor room
    if room["room"] in corridor_rooms:
        # Add the room to the graph as a vertex
        graph[room["room"]] = set()
        
        # Iterate through the walls of the room
        for wall in room["walls"]:
            # If the wall is shared with another room
            if wall["shared"]:
                # Add an edge between the current room and the shared room in the graph
                graph[room["room"]].add(wall["shared_with"])
                if wall["shared_with"] not in graph:
                    graph[wall["shared_with"]] = set()
                graph[wall["shared_with"]].add(room["room"])

# Print the graph to check it has been constructed correctly
print(graph)
```