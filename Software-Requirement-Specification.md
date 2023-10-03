# Supporting Document
[Satellite Operations Services Optimizer Brief](https://github.com/YuJ-Li/Satellite_Operations_Services_Optimizer/blob/main/pdf_Resources/Satellite%20Operations%20Services%20Optimizer%20Brief.pdf)

[SOSO Parameter Description](https://github.com/YuJ-Li/Satellite_Operations_Services_Optimizer/blob/main/pdf_Resources/SOSO%20Paramater%20Description.pdf)

# Software Requirement Specification

## Introduction

### Purpose
The purpose of this document is to build a web-based, user-friendly application to manage and optimize the scheduling of satellite tasks.

### Product Scope
The goal of this application is to enhance the efficiency of scheduling maintenance for satellites and managing image requests sent to them. The application is based on a straightforward state model that mimics the actual satellite constellations, and it provides features to schedule tasks with available satellites in a time-efficient manner. Above all, we hope to maximize satellite productivity and minimize time inefficiencies.

### Definitions and Acronyms
CSA: Canadian Space Agency
SOSO: Satellite Operations Services Optimizer

## Overall Description

### User Needs
Primary users: Operators at ground stations 
- Configure the system to add/remove ground stations and satellites
- Configure constraints of satellites and ground stations
- Schedule maintenance jobs on satellites
- Send requests to satellites to order images

### Design limitations and environmental constraints
The organization mandates the use of free and open-source software libraries in all software development processes.

## System Features and Functional Requirements

1. Add/remove ground stations and satellites

      1.1 The system shall allow users to add new ground stations.

      1.2 The system shall allow users to remove existing ground stations.

      1.3 The system shall allow users to add new satellites to the state model.

      1.4 The system shall allow users to remove existing satellites from the state model.

2. Configure satellite constraints and ground station constraints

      2.1 The system shall allow users to configure the storage capacity, power capacity, and orbit of a satellite.

      2.2 The system shall allow users to configure the location and uplink/downlink rate of a ground station. 

      2.3 The system shall allow users to monitor the health status of satellites.

3. Schedule maintenance jobs

      3.1 The system shall allow users to submit maintenance activity requests, specifying the nature of the activity, duration of the maintenance,  the time window during which maintenance must be performed, and level of urgency. 

      3.2 The system shall have notification mechanisms to inform users of any urgent maintenance that may affect their image orders.

      3.3 The system shall allow users to monitor the progress of maintenance activities of each satellite.

      3.4 The system shall send notifications to users when the maintenance activities are successfully planned.

      3.5 The system shall send notifications to users when the maintenance activities are successfully completed.

      3.6 The system shall provide a history of maintenance activities.

4. Request images

      4.1 The system shall allow users to submit a request of one single image to available satellites, specifying the imaging location, imaging type, time to image by, revisit frequency, and level of urgency.

      4.2 The system shall allow users to submit requests consisting of multiple images to available satellites, with each specifying the imaging location, imaging type, time to image by, revisit frequency, and level of urgency.

      4.3 The system shall allow users to choose among automatically retry, manually retry and cancel in case the action of taking image fails.

      4.4 The system shall allow users to monitor the status of their requests.

      4.5 The system shall allow users to modify or cancel their requests if they meet certain criteria and constraints. 

      4.6 The system shall send notifications to users when the requests for image are successfully scheduled.

      4.7 The system shall send notifications to users when the requested images are successfully sent back from the satellites.

      4.8 The system shall allow users to view their image request history.

      4.9 The system shall generate an image ID when the request is successfully scheduled, allowing users to track the lifecycle of the image.

5. Schedule optimization

      5.1 The system shall have a scheduling algorithm capable of optimizing the allocation of the time resources on satellites and ground stations, to meet user image order requirements and maintenance activities.

      5.2 The algorithm shall meet the following objectives:
      - Fulfill as many orders as possible. Note that it may not be possible to fulfill all orders.
      - Use as few resources as possible.
      - Equally use space-based assets.

      5.3 The algorithm should prioritize urgent or time-sensitive requests while considering overall system efficiency.

      5.4 The scheduling process should be largely automated, requiring minimal manual intervention.

      5.5 The system shall consider various constraints for scheduling, including but not limited to:
      - Satellite storage capacity for images.
      - Power availability for imaging payload.
      - Ground station availability.
      - Communication windows between satellites and ground stations.

      5.6 The system shall generate two types of schedules:
      - Satellite Schedule: A detailed list of actions to be executed by each satellite, including image acquisition and maintenance activities. The schedule should include upload times for command execution.
      - Ground Station Schedule: A schedule indicating when each ground station is allocated for uplinking and downlinking with specific satellites from the constellation.

## Nonfunctional Requirements

1. Reliability:
      - The system shall have robust error handling mechanisms to handle unexpected events, system failures.
      - It should provide recovery procedures to mitigate the impact of failures on image acquisition and maintenance activities.

2. Security:
      - User authentication and authorization mechanisms shall be implemented to ensure data security and user privacy.
      - The system shall log system configuration changes.

3. Usability:
      - The system shall provide a user-friendly web-based interface for users to configure the system and to submit requests of images and maintenance.
4. Maintainability:
      - Users shall have a mechanism to provide feedback on the system's performance and suggest improvements.
      - Ongoing technical support and maintenance shall be provided to address issues, apply updates, and improve system performance.

5. Compliances:
      - The system should adhere to relevant industry standards and regulations related to satellite operations and data privacy.


