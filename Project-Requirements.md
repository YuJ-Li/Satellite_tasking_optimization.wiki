# Documents
[Satellite Operations Services Optimizer Brief](https://github.com/YuJ-Li/Satellite_tasking_optimization/blob/main/pdf_Resources/Satellite%20Operations%20Services%20Optimizer%20Brief.pdf)

**1. User Interface and User Management:**
* The system shall provide a user-friendly web-based interface for users to submit image orders and monitor the status of their orders.
* User authentication and authorization mechanisms shall be implemented to ensure data security and user privacy.
* Users should be able to view their request history and receive notifications on the status of their request.

**2. Request Management:**
* The system shall allow users to submit request of images, specifying location, time constraints, and image types.
* Image requests may consist of multiple individual images, each with its own set of constraints.
* Users shall have the ability to modify or cancel their image requests if they meet certain criteria and constraints.

**3. Satellite Maintenance Activities:**
* The system shall accept maintenance activity requests from satellite operators, specifying the nature of the activity and the required time window.
* Maintenance activities should be scheduled in a way that minimizes disruption to image acquisition operations.
* Notification mechanisms shall be in place to inform users of any scheduled maintenance that may affect their image orders.

**4. Constraints Handling:**
* The system shall consider various constraints for scheduling, including but not limited to:
    * Satellite storage capacity for images.
    * Power availability for imaging payload.
    * Ground station availability.
    * Communication windows between satellites and ground stations.
    * Time-sensitive constraints specified by users.
* The system shall automatically resolve conflicts between constraints and provide efficient scheduling solutions.

**5. Scheduling Algorithm:**
* The system shall employ a scheduling algorithm capable of optimizing the allocation of resources, including satellites and ground stations, to meet user image order requirements and maintenance activities.
* The algorithm should prioritize urgent or time-sensitive requests while considering overall system efficiency.

**6. Automated Scheduling:**
* The scheduling process should be largely automated, requiring minimal manual intervention.
* Automated notifications should be sent to users when their image requests are scheduled and when maintenance activities are planned.

**7. Output Generation:**
* The system shall generate two types of schedules:
    * Satellite Schedule: A detailed list of actions to be executed by each satellite, including image acquisition and maintenance activities. The schedule should include upload times for command execution.
    * Station Schedule: A schedule indicating when each ground station is allocated for uplinking and downlinking with specific satellites from the constellation.

**8. Configurability:**
* The system shall allow administrators to configure system parameters, such as priority rules, maintenance activity handling, scheduling preferences, and constraints.
* Configuration changes should be logged and auditable.

**9. Monitoring and Reporting:**
* The system shall provide real-time monitoring capabilities for administrators to track the status of image requests, maintenance activities, and system health.
* Comprehensive reports and logs shall be generated for auditing and performance analysis purposes.

**10. Error Handling and Recovery:**
* The system shall have robust error handling mechanisms to handle unexpected events, system failures, or conflicts in scheduling.
* It should provide recovery procedures to mitigate the impact of failures on image acquisition and maintenance activities.

**11. Feedback Mechanism:**
* Users shall have a mechanism to provide feedback on the system's performance and suggest improvements.

**12. Backup and Disaster Recovery:**
* A robust backup and disaster recovery plan shall be in place to ensure data integrity and system availability in case of unforeseen events.

**13. Compliance:**
* The system should adhere to relevant industry standards and regulations related to satellite operations and data privacy.

**14. Testing and Validation:**
* Rigorous testing procedures shall be defined and executed to validate the system's functionality, performance, and reliability before deployment.

**15. Deployment and Support**
* The system shall be deployed in a reliable hosting environment with redundancy and failover capabilities.
* Ongoing technical support and maintenance shall be provided to address issues, apply updates, and improve system performance.