Welcome to the DriverAwareness wiki!

[Video](https://youtu.be/rNhcBHKiGik)

# Design

![](https://github.com/Tauvic/DriverAwareness/blob/master/doc/DriverCoach.png)
Car driving status
* Parked
* Driving
* Turn left/right

Vehicle Sensors:
* Acceleration G/Meter (left/right turn, break, car accelerate, lane changes)
* Velocity OBD2/Connector (car driving speed)
* Gear settings ()
* GPS (optional, gps for location but also velocity)


Camera to detect driver
* Webcam 30 fps
* Locate face


# Proof of concept

Limitations:
* No vehicle sensors because we don't have OBD2 connectivity now
* Simulate car driving status 

Release 1:

System: Laptop, Webcam

* Locate face
 * Able to locate face with 30 fps
 * Can handle head turn left/right x degrees
 * Can handle head up/down x degrees
* Detect
  * Look forward
  * Look left/right/rear mirror
  * Closed eyes (sound alarm)

