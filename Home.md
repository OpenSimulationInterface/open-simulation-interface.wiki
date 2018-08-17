# Welcome to the **open-simulation-interface** wiki!

## What is it?

The Open Simulation Interface (OSI) is a generic interface for the environmental perception of automated driving functions in virtual scenarios.

As the complexity of automated driving functions rapidly increases, the requirements for test and development methods are growing. Testing in virtual environments offers the advantage of completely controlled and reproducible environment conditions.

In this context, OSI defines generic interfaces to ensure modularity, integrability, and interchangeability of the individual components:

![](https://user-images.githubusercontent.com/40625995/44273043-a71a7080-a23e-11e8-8a11-c73a3f3b4843.png)

For further information, please have a look at the [project vision](https://github.com/OpenSimulationInterface/open-simulation-interface/wiki#additional-information-and-vision) and the [documenation](https://github.com/OpenSimulationInterface/open-simulation-interface/wiki#documentation). 

## Updates

* [Download an official release.](https://github.com/OpenSimulationInterface/open-simulation-interface/releases)
* [Visit the development repository.](https://github.com/OpenSimulationInterface/open-simulation-interface)

## Documentation

* [Visit the doxygen documentation of the actual GitHub Master Branch](https://opensimulationinterface.github.io/open-simulation-interface/)

## Changelog

* [Find out about the changes introduced by OSI 3.0](https://github.com/OpenSimulationInterface/open-simulation-interface/files/2297162/osi_overview_v2.2_vs_v3.0.pdf)

## Discussion

* [Visit the issue list.](https://github.com/OpenSimulationInterface/open-simulation-interface/issues)

## Academic links

* The research is published at the Technical University Munich (TUM)
  [Research Report](https://www.hot.ei.tum.de/forschung/automotive-veroeffentlichungen/)

## Additional information and vision

In order to achieve widespread use of driving simulators for function developers, the connection between the function development framework and the simulation environment has to rely on generic and standardized interfaces. An easy and straightforward compatibility between automated driving functions and the variety of available driving simulation frameworks is made possible by OSI. OSI was developed exactly for this purpose and addresses the emerging standard ISO 23150 for real sensors' standardized communication interface.

OSI contains an object-based environment description using the message format of the [protocol buffer library](https://github.com/google/protobuf/wiki) developed and maintained by Google. OSI defines top-level messages that are used to exchange between separate models. Top-level messages defines the **GroundTruth** interface, the **SensorData** interface and, since OSI version 3.0.0, the **SensorView** / **SensorView** configuration interfaces and the **FeatureData** interface.

The **GroundTruth** interface provides an exact view on the simulated objects in a global coordinate system, the ground truth world coordinate system. This message is populated using the data available internally and then published to external subscribers by a plugin within the driving simulation framework. Depending on the external subscriber, the **GroundTruth** message may be individually restricted to reduce the data to be exchanged to the necessary level (e.g. **SensorView**).

The **FeatureData** interface provides a list of simple features in the reference frame of the respective sensor of a vehicle for environmental perception. It is generated from a **GroundTruth** message and may serve as input for a sensor model that simulates object detection or feature fusion of multiple sensors.

The **SensorData** interface describes the objects in the reference frame of a vehicle for environmental perception. It is generated from a **GroundTruth** message or from one or several **FeatureData** messages and can either be used to directly connect to an automated driving function using ideal simulated data, or may serve as input for a sensor model simulating limited perception as a replication of real world sensor behaviour. 

The **SensorViewConfiguration** interface is the configuration setting for the **SensorView** to be provided by the environment simulation. This message can be provided by the sensor model to the environment simulation, in which case it describes the input configuration that is desired by the sensor model. In response the environment simulation will configure the input and provide a new message of this type, which describes the actual configuration that it is going to employ. The two can and will differ, when either the environment simulation does not support a given requested configuration, and/or when the requested configuration allowed for multiple alternatives, in which case the set configuration will only contain the alternative chosen. It should be noted that this message is not intended to provide for parametrization of a generic sensor model, but rather for the automatic configuration of an environment simulation in order to supply the necessary input to it, depending on its actual configuration.

The **SensorView** interface is derived from **GroundTruth** and used as input to sensor models. The **SensorView** information is supposed to provide input to sensor models for simulation of actual real sensors. All information regarding the environment is given with respect to the virtual sensor coordinate system, except for the individual physical technology-specific data, which is given with respect to the physical sensor coordinate system specified in the corresponding physical sensor's mounting position, and the global ground truth, which is given in global coordinates.

The authors' vision is to be able to connect any automated driving function to any driving simulator and emerging new hardware sensor generations with a standardized ISO 23150 interface. This will simplify integration and thus significantly strengthen the accessibility and usefulness of virtual testing.

