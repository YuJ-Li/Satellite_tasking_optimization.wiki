Time## Time
Monday, Oct 2 2023, 19:00 - 20:00

## In attendees
Noshin Saiyara Chowdhury, Kaifan Zheng, Chun Li, Yujin Li


## Discussions
* Complete the UML Diagram

![](https://github.com/YuJ-Li/Satellite_Operations_Services_Optimizer/blob/main/models/UML_model.png)

## Question for next Meeting (with supervisor):
Ground station:
- How exactly does the station mask affect signal transmission?
- A station requires 5 minutes between individual contacts to reconfigure: what does that mean?

Satellite:
- Does TLE gives us information about the real location at the requested time? How do we interpret it?

Image order
- Image type: x, y, z are input of each image or it’s fixed for a certain type of image (set during configuration?)
- Priority type: just high&low or more options (1,2,3,4,...)

Maintenance
- The target here is the satellite undergoing maintenance or the part of the satellite that is under repaired?

Satellite activity schedule
- For image activities, do we also send imaging location and delivery time (as indicated in imaging task)?

Other
- Is outage request on satellite also a task that would be sent in satellite schedule?

