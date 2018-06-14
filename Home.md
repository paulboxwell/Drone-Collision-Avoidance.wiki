Welcome to the Drone-Collision-Avoidance wiki!


Following the completion of my dissertation, it is proposed that I continue to develop the algorithm for identifying safe routes.

Currently the check function works in three distinct stages. There have also been instances where it has failed. These failures need to be identified and changes made to prevent.

Additional goal of refining the algorithm to ensure it is mathematically at its simplest and problematically at its most efficient.


A Point is a GPS location (Lat and Lng) and an associated time. When printed as text, each Point will be Time, Lat and Lng separated by a comma.
A Route is a list of Points. When a whole route is printed as text, each Point will be separated by a semi-colon. 

Example Route:    

 0, 51.134097971882, -1.4361769720936;  20, 51.259681511191, -1.9503773142208;
 ^         ^                 ^
 Time      Lat               Lng


Constants:
Min_Dist = 6000 meters
Min_Time = 60 seconds


Assumption:
The drone could be anywhere along its route between the start and end of each segment +/- the time constant