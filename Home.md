# Infrastructure Abstraction

The tng-sp-ia repository is the evolution of the Infrastructure Abstraction (IA) component, replacing the old [son-sp-infrabstract](https://github.com/sonata-nfv/son-sp-infrabstract) repository.

## Refactoring Motivations

The old IA internal architecture was based in a specialization approach, where new VIMs or WIMs can be added by extending the respective Abstract Class. For example, to add the Openstack/HEAT VIM, the respective HEAT_VIM Class must be implemented by coding the particular infrastructure interactions using the HEAT service. The same if you want to add the OpenDayLigth/VTN WIM, which will require the extension on the WIM Abstract Class. The old IA was stored in a single repository and runs of top of 2 containers, 1 running all VIM modules and another running all WIM modules.

Although this approach seems modular, it has some problems:
 * **Lock** the developers to a particular **programming language**: Java, a language decreasing in popularity and with known issues regarding memory consumption, in particular running within docker containers;
* Every time a small change is made on any module, the whole components has to be compiled, tested and containerized, making **DevOps** approaches **highly inefficient**;
* If different players contribute for different modules, it can be **difficult to manage** within a single code **repository**.

Considering all those reasons, it was decided to perform a IA refactoring, in order to fix them.

## Old Architecture
 
The Architecture of the old IA is depicted in the Figure below. Here you can see the deployment of the VIM and WIM containers and their modules inside. **Both containers comprise the IA component** and interact with the other internal components (mainly the MANO Framework) through a Message Bus (RabbitMQ), by using a predefined set of message requests and responses. 

![Old IA Architecture](https://github.com/sonata-nfv/tng-sp-ia/blob/master/images/old_IA.png)

Common to all VIM/WIM modules is an NorthBound Interface **(NBI) function**, which is able to receive messages, unpack them and identify the VIM/WIM module to which it corresponds, and redirect the message internally to it. On return, the NBI function receives the data, packs it and **sends the response** back to the **IA-outside** through the **Message Bus**. In some messages, e.g. collect resources for all available VIMs, multiple VIMs may be queried to collect data. In this case, they are sequentially requested, the response data is appended, packed together to form the response, and sent it back towards the IA-outside.

The code for both containers is stored in a **single repository**.

## New Architecture

The solution to fix the issues that motivated this IA refactoring can be summarized as follows:
* Create a **NBI** sub-component fully detached from the different VIM/WIM plug-ins, and running in a container;
* Create a **VIM/WIM wrapper** sub-components isolated from NBI, and running each in a single container;
* Introduce an **internal Message Bus** (RabbitMQ), used to communication between the NBI and the VIM/WIM plug-ins;
* Within the internal Message Bus, plug-in have its own topics, isolating the traffic from each others' (e.g. ia.deployment.**heat**)
* Unlike before, **VIMs and WIMs** share a **common NBI**, which acts as proxy for the different plug-ins;
* The **NBI** runs in a single containers and is maintained in an isolated repository;
* **Each VIM/WIM plug-in** runs in a single containers and is maintained in an **isolated repository**;

The Architecture of the new IA is depicted in the Figure below. Here you can see the multiple containers, 1 for NBI and N for each plug-in, as well as the internal Message Bus to interconnect them. The different topics are also shown, given that the Message Bus basically multiplies the messages coming from IA-outside by the number of VIMs and WIMs. 

Using this architecture, the requests that involve the contribution of multiple VIMs/WIMs can be more efficient, as instead of going sequentially through all and append data, a parallel request can be sent to all simultaneously (sort of multicast) and respond when all have successfully responded.

Beyond messaging interaction, proxying and redirection functions, the NBI is also responsible to store in the database data which is common to all plug-ins, e.g. to provide the list of available VIMs/WIMs. Actually, some API requests e.g. asking for available VIMs/WIMs, doesn't need to be forwarded to the plug-ins, but instead they are directly responded by the NBI sub-component.

![New IA Architecture](https://github.com/sonata-nfv/tng-sp-ia/blob/master/images/new_IA.png)

## Gradual Evolution

As the Java 8 has some issues running into containers, to reduce resources consumption, it could be required to decrease the number of IA related containers. The proposed approach keeps the NBI Container and concentrates all VIM/WIM plug-ins into a single Container. The Figure below depicts this model, merging all VIMs and WIMs into a Big Container.

![Joint VIM/WIM IA Architecture](https://github.com/sonata-nfv/tng-sp-ia/blob/master/images/interim1_IA.png)

From the Big Container situation, some plug-ins can be gradually moved out from the Big Container to an isolated Container. Also new Containers will be placed from scratch in an Isolated Container. The Figure below depicts this model. Using the internal Message Bus this is transparent, and there is nothing to change on the NBI. Only the plug-in that is moved out needs to be removed from the Big Container.

![Transition IA Architecture](https://github.com/sonata-nfv/tng-sp-ia/blob/master/images/interim2_IA.png)

*Note: This Gradual evolution will be only required in case we cannot find a solution for Containers with Java-components.*

### Documentation
1. [Refactoring Motivations](https://github.com/sonata-nfv/tng-sp-ia/wiki/Refactoring-Motivations)
2. [NBI-WRAPPER-Interface](https://github.com/sonata-nfv/tng-sp-ia/wiki/NBI-WRAPPER-Interface)