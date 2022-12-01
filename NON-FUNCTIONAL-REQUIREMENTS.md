# Performance Requirements
* The user shall wait no longer than 5 seconds to see any required online or offline information. 
* The subsystems involved shall save video events automatically, after a delay of no longer than 15 seconds.

# Security Requirements
* NDAA: Cameras from Chinese production are potential security risks, isolate these from the local network. Use guidance from the National Defense Authorization Act accordingly.
* STORAGE: All stored information (video or events) shall be stored both locally and remotely (cloud).
  * TIMESTAMPS: All stored video information or events shall contain timestamps.
  * FIFO: All stored information shall be deleted automatically, depending on the storage capacity.
  * NO-WIFI: All transmissions from the source (cameras), locally and to the cloud are bound to wires.

# Software Quality
Priority of all quality attributes:
1. Robustness
2. Reliability
3. Testability
4. Usability (ease of use)
5. Availability
6. Correctness
7. Maintainability
8. Adaptability
9. Flexibility
10. Interoperability
11. Portability
12. Reusability

# Business Rules
* Use at least three roles: 'admin' (administration), 'user' (network access), and operator (live feeds).
  * The 'admin' role is used for administration purposes, by humans only.
  * The 'user' role is used for accessing stored video information in the local network, by humans only.
  * The 'operator' role is used for accessing the live camera feeds, for automation purposes only.

# Other Requirements
* The language in this application is English.
* Other languages (DE/I/F) are not anticipated.


