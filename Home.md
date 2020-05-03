# Architecture
The basic idea is shown below on the deploy diagram:
[[images/DeployDiagram.png]]

Instead of Raspberry PI, it is possible to use other SBC but it needs to satisfy these requirements:
* Known intrinsic camera parameters
* 850 nm narrow band-pass filter on a camera
* 850 nm LED ring
* Low distortion camera lens

Communication:
* [MQTT](http://mqtt.org/) protocol with [msgpack](https://github.com/msgpack/msgpack-c/wiki) payload.
* MQTT Broker - [Mosquitto](https://mosquitto.org/)
* All cameras and Mosquitto broker are discovered through [avahi](https://www.avahi.org/) zeroconf protocol so no manual configuration is needed

## Simulation
It is possible to simulate the motion capture scene with RPIMoCapSimClient. It is useful mainly during algorithm development.
[[images/RPIMoCapSimClient_base.png]]
Main features:
* Create or remove the virtual camera
* Change properties of virtual cameras (FPS, Position, and Rotation)
* Control of calibration wand position and rotation
* View of simulation scene for reference
