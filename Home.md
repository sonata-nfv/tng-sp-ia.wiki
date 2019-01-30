# Infrastructure Abstraction

The tng-sp-ia repository is the evolution of the Infrastructure Abstraction (IA) component, replacing the old [son-sp-infrabstract](https://github.com/sonata-nfv/son-sp-infrabstract) repository.

In the TANGO Service Platform the Infrastructure Abstraction plays the role of an abstraction layer between the MANO framework and the underlying (virtualised) infrastructure. The Infrastructure Abstraction allows the MANO's entities to interact with the infrastructure, regardless of the specific technology used to manage it. It exposes interfaces to manage service and VNF instances, retrieve monitoring information about the infrastructure status, reserve resources for services deployment, configure networking aspects. It is composed of two different modules, the Infrastructure abstraction North Band Interface (IA-NBI) and the VIM/WAN Wrappers (IA-Wrappers). The IA-NBI is responsible for exposing an interface to interact with different vendors of VIMs/WIMs, throught the correct IA-Wrappers. The IA-Wrappers manage computational, network or storage resource in one or more NVFi Points of Presence to the TANGO MANO framework, and allows the service platform to manage network resources connecting different NFVi-PoPs in a vendor agnostic fashion, in order to provide connectivity to the deployed services.

## Documentation 
### IA
1. [Refactoring Motivations](https://github.com/sonata-nfv/tng-sp-ia/wiki/Refactoring-Motivations)
2. [Architecture Evolution](https://github.com/sonata-nfv/tng-sp-ia/wiki/Architecture-Evolution)
3. [Introduction](https://github.com/sonata-nfv/tng-sp-ia/wiki/Introduction)
4. [WAN Infrastructure Manager](https://github.com/sonata-nfv/tng-sp-ia/wiki/WAN-Infrastructure-Manager)
5. [Possible-cases-for-the-WIM-Wrappers](https://github.com/sonata-nfv/tng-sp-ia/wiki/Possible-cases-for-the-WIM-Wrappers)
6. [IA-NBI-Architecture](https://github.com/sonata-nfv/tng-sp-ia/wiki/IA-NBI-Architecture)
7. [IA RabbitMQ Internal Interface](https://github.com/sonata-nfv/tng-sp-ia/wiki/IA-RabbitMQ-Internal-Interface)
8. [RabbitMQ API Reference](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference)
9. [Rest API Reference](https://github.com/sonata-nfv/tng-sp-ia/wiki/Rest-API-Reference)
10. [Usage and examples](https://github.com/sonata-nfv/tng-sp-ia/wiki/Usage-and-examples)
11. [QoS](https://github.com/sonata-nfv/tng-sp-ia/wiki/QoS)
12. [Miscellaneous](https://github.com/sonata-nfv/tng-sp-ia/wiki/Miscellaneous)

### IA-Wrappers
1. [HEAT Wrapper (OpenStack)](https://github.com/sonata-nfv/tng-sp-ia/wiki/HEAT-Wrapper)
2. [OVS Wrapper (SFC)](https://github.com/sonata-nfv/tng-sp-ia/wiki/OVS-Wrapper)
3. [VTN Wrapper](https://github.com/sonata-nfv/tng-sp-ia/wiki/VTN-Wrapper)
### Installation
1. [IA Build and Installation](https://github.com/sonata-nfv/tng-sp-ia/wiki/IA-Build-and-Installation)