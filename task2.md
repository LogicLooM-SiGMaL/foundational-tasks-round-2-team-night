# Please write your answers for Task 2 here ...
# Activity 1
SELECT name, rank
FROM crew;

# Activity 2
SELECT ship_name, ship_type
FROM ships;

# Activity 3
SELECT map_name, treasure_location
FROM maps;

# Activity 4
SELECT c.name, s.ship_name
FROM crew c
JOIN ships s ON c.ship_id = s.ship_id;

# Activity 5
## To find all routes with their distance
SELECT r.route_id, s.ship_name, r.start_location, r.end_location, r.distance_km
FROM routes r
JOIN ships s ON r.ship_id = s.ship_id;
## To find the longest journey
SELECT r.route_id, s.ship_name, r.start_location, r.end_location, r.distance_km
FROM routes r
JOIN ships s ON r.ship_id = s.ship_id
ORDER BY r.distance_km DESC
LIMIT 1;

# Activity 6
SELECT rank, COUNT(*) AS num_pirates
FROM crew
GROUP BY rank;

# Activity 7
SELECT m.map_name
FROM maps m
JOIN routes r ON m.treasure_location = r.end_location
JOIN ships s ON r.ship_id = s.ship_id
WHERE s.ship_name = 'The Black Pearl';

# Activity 8
SELECT s.ship_name
FROM ships s
JOIN crew c ON s.ship_id = c.ship_id
GROUP BY s.ship_name
ORDER BY COUNT(c.crew_id) DESC
LIMIT 1;
