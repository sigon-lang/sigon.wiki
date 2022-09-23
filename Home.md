### What is Sigon?

Sigon is a framework for developing agents as Multi-Context Systems (MCS). Its main goal is to enable modeling agents according to existing architectures or to create new ones. MCSs allow the modular representation of information exchange among heterogeneous sources. In MCSs, each context describes different sources that can be integrated with other contexts via special rules called bridge-rules. In Sigon, one can create custom contexts and bridge-rules to model intelligent agents. 


### How to build MCS-agents using Sigon

In Sigon, the agent's contexts (mental capabilities and resources) and bridge-rules are described in a file with **.on** extension. This file is the entry point that will be used to develop the agent.

#### Syntax of a .on file


The agent's contexts are defined in a file with .on extension. A Sigon's agent must have at least one context, the Communication Context (CC). The Communication Context is the interface between the agent and the real-world. A Communication Context must have at least one sensor and one actuator. A sensor $S_i$ is an ordered pair as follows:

$S_i = (\omega, \chi)$

where $\omega$ is the sensor identifier and $\chi$ is a function that maps an observation for a perception. An actuator $A_j$ is an ordered pair as follows:

$A_j = (\rho, \alpha)$

where $\rho$ is the actuator identifier and $\alpha$ is the action to be performed. In summary, the first parameter is the sensor or actuator name, and the second one is the implementation that must defined by the developer. Following is a snippet of how a Communication Context with one sensor and one actuator can be defined:

```
communication:

    sensor("imageSensor", "sensors.ImageSensor").
    actuator("sendData", "actuators.SendData").

```
In Python, the sensor's and actuator's implementations must be define in modules. For instance, the imageSensor  must be implemented inside of a module called sensors and its design must be defined in the ImageSensor class.


#### Creating an agent


### Example


### How to build custom sensors

In Sigon, a communication context is responsible for creating an interface between the agent and its environment. Since one of Sigon's goals is to provide flexible ways of processing different data types, the communication context should process these data and create new perceptions to be used during the agent's reasoning cycle. To integrate different data types, one must define custom sensors, how the data is processed, and how it is integrated with the communication context. A custom sensor implementation must define the following operation to map an observation to a perception:
* How the perceived data are processed and transformed into a perception;
* How the perception will be added into the Communication Context;
* How the Communication Context can verify whether a perception exists.


### How to build custom contexts and bridge-rules

    


### Roadmap

1. Create Unit and integration tests;
2. Improve existing grammar;
3. Refactor bridge-rules execution.


