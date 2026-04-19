# Emergency-AI-systemThe Smart Emergency AI System is a Python-based desktop application built using Tkinter that helps find the shortest route from a patient's location to the hospital using the A (A-Star) Algorithm*.

This system simulates emergency response optimization by calculating the fastest route and estimating travel time.

⚙️ Features
🧑‍⚕️ Add patient emergency requests
📍 Select location (Sector 17 / Sector 22)
🚨 Choose emergency type (Heart Attack, Accident, Fire, etc.)
🧠 Uses A Algorithm* for shortest path calculation
🛣️ Displays:
Best route
Distance
Estimated time
🧹 Clear input and output easily
🧠 Algorithm Used
A* (A-Star) Algorithm
Combines:
g(n) → actual cost from start
h(n) → heuristic (estimated cost to goal)
Formula:
f(n) = g(n) + h(n)
Ensures optimal and efficient pathfinding
🗺️ Graph Structure
Hospital <--> Sector 17 (4 km)
Hospital <--> Sector 22 (2 km)
Sector 17 <--> Patient (6 km)
Sector 22 <--> Patient (3 km)
📦 Requirements

Make sure you have Python installed.

Libraries used:

tkinter (built-in)
heapq (built-in)

No external installation required ✅

▶️ How to Run
Save the file as:
smart_emergency.py
Run the program:
python smart_emergency.py
🖥️ User Interface
Enter Patient Name
Select Location
Select Emergency Type
Click:
✅ "Save Request"
🚑 "A* Emergency Route"
🧹 "Clear"
📊 Output Example
🚑 EMERGENCY ROUTE (A*)

From: Sector 22 → Hospital

Route: Sector 22 → Hospital
Distance: 2 km
Estimated Time: 3.0 minutes

Patient: Rahul
Emergency: Heart Attack
📈 Assumptions
Average ambulance speed = 40 km/h
Graph is predefined (can be expanded)
Heuristic values are estimated manually
🚀 Future Improvements
🌍 Real-time map integration (Google Maps API)
📡 Live traffic updates
📱 Mobile version
🧾 Database for storing patient history
🧠 AI-based emergency prioritization
