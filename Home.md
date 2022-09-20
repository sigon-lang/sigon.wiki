### What is Sigon?

Sigon is a framework for developing agents as Multi-Context Systems (MCS). Its main goal is to enable modeling agents according to existing architectures or to create new ones. MCSs allow the modular representation of information exchange among heterogeneous sources. In MCSs, each context describes different sources that can be integrated with other contexts via special rules called bridge-rules. In Sigon, one can create custom contexts and bridge-rules to model intelligent agents. 


### How to build MCS-agents using Sigon

In Sigon, the agent's contexts (mental capabilities and resources) and bridge-rules are described in a file with **.on** extension. This file is the entry point that will be used to develop the agent.

#### Syntax of a .on file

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


