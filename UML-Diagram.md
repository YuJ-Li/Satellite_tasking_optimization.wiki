![](https://github.com/YuJ-Li/Satellite_tasking_optimization/blob/main/models/UML_model.png)

## Constraints
1. The Image type parameter provides the area around that must be within the Field Of View of the spacecraft to successfully take the image.
2. A station can only receive a signal from one satellite at a time.
3. A station requires 5 minutes between individual contacts with satellites to reconfigure.
4. Some maintenance requests will have durations that equal the window in which they must occur, in this case it means the maintenance must occur at that time. Other maintenance requests will be shorter than the window in which they must be completed is, in those cases it is up to the planning algorithm to schedule them in such a way as to minimize the impact.
5. Satellites can still receive Satellite Activity schedules during a maintenance period.
6. Image size depends on Images type, and Images type shall be configurable.
7. Duration of downlinking depends on the Image size and downlinking rate of the designated ground station.
