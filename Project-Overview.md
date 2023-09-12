# Background
Satellites are a key component of our everyday life. From weather forecasting,
telecommunication networks, to GPS navigation they are essential to many systems we use on a
daily basis. In order to help keep up with the rising demand of earth observation capabilities there
is a new five satellite constellation of imaging satellites that will be launched shortly into a sunsynchronous low-earth orbit. Each satellite is an identical copy of the other and will be placed
into orbit equally spaced apart. These satellites will then be used to image the earth night and
day based on the needs of a diverse set of users. Communication with satellites is typically done
through large ground based antennas. While the new constellation of satellites does have a
globally distributed network of stations this still means that there will only be certain times where
the satellite is able to be commanded and data is able to be retrieved. Imaging activities are not
the only commands that will need to be sent to the satellite. In order to ensure a healthy
constellation, there are certain activities that may need to be performed periodically (i.e., battery
calibration and/or orbital maneuvers). Each satellite will also have limits with respect to storage
space for images, power to operate the imaging payload, and a variety of other constraints that
will have to be accounted for when planning the activities.

# Main Objectives
Your objective is to design and create a web-based software system capable of scheduling and
downlinking images ordered by users amid a wide variety of constraints. The system should be
configurable while also being largely automated, not requiring any user-intervention to carry out
the nominal process. While automation is critical it is still important to allow users of the system
to observe the state of the system and the status of the various submitted orders. 

