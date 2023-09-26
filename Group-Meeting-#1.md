## Time
Saturday, Sep 23 2023, 18:00 - 20:00

## In attendees
Noshin Saiyara Chowdhury, Kaifan Zheng, Chun Li, Yujin Li

## Decisions
* Programming Language using: Python
* Some free libraries that we are going to use:
```
skyfield.api
vpython

```

## Discussions
* Gantt Chart
![](https://github.com/YuJ-Li/Satellite_tasking_optimization/blob/main/planning/Online%20Gantt%2020230925.png)
* [Part of the UML Diagram](https://github.com/YuJ-Li/Satellite_tasking_optimization/blob/main/models/UML_model.drawio.pdf)

## Question for next Meeting (with supervisor):
* Do we need to optimize the schedule for ground stations?
* Ground station uplink what?
* Does the maintenance task also need to revisit frequency?
* Do we send the ground station schedule to the satellite?
* What does an image task look like? Time to image by is a day or a specific time? What is the typical duration for an image task?
* Can a satellite transfer data to the ground station while imaging?
* Can the satellite drop images to any ground station? Or does it have to send it back to the one that requests the image?
* Do we need to simulate the battery? How does it charge and how does it affect the requests for images? How does the state model get an update on the battery %?
* Is the ground station multi-threaded?
