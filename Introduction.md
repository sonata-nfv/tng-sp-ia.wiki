The IA-NBI is one of the components of the Infrastructure Abstraction layer. It enables the interaction between the Service Platform components and one or more VIM/WIM. The others components of the Infrastructure Abstraction layer are the wrappers for the different VIM/WIM implementations. Using this specific wrappers, the IA-NBI exports a common interface to the Service platform to manage computational and storage resource, deploy and manage services, provide necessary instance information for the monitoring and management facilities of the service platform.
Currently, available wrappers, in this repo, are:
* HEAT Wrapper
* OVS Wrapper
* VTN Wrapper
* Mock Wrapper

Currently, available wrappers, outside this repo, are:
* [k8s Wrapper](https://github.com/sonata-nfv/tng-sp-ia-k8s)
* [tapi Wrapper](https://github.com/sonata-nfv/tng-sp-ia-wtapi)
* [emu Wrapper](https://github.com/sonata-nfv/tng-sp-ia-emu)

## Functions
The IA implements the following functions:
* VIM/WIM Abstraction: The interface exposed to the MANO framework entities is technology independent. It implements methods and APIs to deploy services, retrieve the VIM/WAN(s) status and manage resources, independently from the technology used to manage the virtual infrastructure.
* Resource Discovery: The IA-NBI exposes information from the VIM in an abstract form to the MANO framework, collecting and fetching information on resource availability and infrastructure status through the message bus API.

## Features
The IA-NBI implements the following features:
* Virtual Infrastructure management and configuration: The IA-NBI allows the Service Platform Operator to register or deregister a VIM/WIM(s) to be used by the MANO framework to deploy services, list the available VIM/WIM(s), along with information about their status and their resource availability and configure them.
* Deploy and control the lifecycle Service Instance: The IA-NBI allows the Service Platform Orchestrator to deploy a new service instance and its relevant VNFs, trigger its execution and configuration and remove it.
* WAN Infrastructure Manager: The IA-NBI allows the Service Platform Orchestrator to provides connectivity services between the NFVI-POPs and connectivity to Physical Network Functions. 

## Wrapper data model

The IA offers the technology independent view of the resource to the MANO framework through the concept of VIM/WIM wrappers. These wrappers hide status, configurations, functions and implementations which are specific for each technology (OpenStack, OpenDaylight, VTN, etc...). 
Wrappers are divided into four categories:
* Compute VIM Wrapper: Wraps a VIM to deploy virtual machines, create virtual networks, virtual routers and virtual ports.
* Network VIM Wrapper: Wraps a VIM to deploy rules and rule sets to enforce Service Function Chaining or other network policies.
* Storage VIM Wrapper: Wraps a VIM to store and retrieve VDU images.
* WIM Wrapper: Wraps a WIM to provides connectivity between the NFVI-POPs.

Each of this wrappers is designed to be an interface, offering specific functions which are combined to implement the IA API. Compute, Network and Storage VIM wrappers are considered as the three parts of a NFVI-PoP, so to able to store Virtual Machines (VMs) images, deploy these VMs and configure their internal networking. For this reason, for each Compute wrapper registered to the IA, there must be a relevant Storage wrapper to store the images needed for the service deployment, and a relevant Network wrapper to enforce network configuration on the instances of these images.

## Wrapper architecture

The figure below presents a simplified architecture of the internal components of the VIM/WIM Wrappers. 

![Software Architecture of the upper part of the WIM Infrastructure Adaptor.](https://github.com/sonata-nfv/tng-sp-ia/wiki/images/Wrapper_arch.png)

Northbound-wise, the VIM/WIM wrapper interfaces with the RabbitMQ Message Bus. Southbound-wise, the VIM/WIM wrapper interfaces with the VIM(s) or WIM(s). A specific wrapper is used depending of VIM/WIM implementation and supported interfaces. 