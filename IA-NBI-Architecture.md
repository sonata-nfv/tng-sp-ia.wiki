# VIM Adaptor Architecture
This section describes the Internal Architecture of the VIM Adaptor. The module is conceptually divided into two parts. The upper part of the VIM Adaptor realizes the interface toward the service platform, exposing its API through the message bus. The use of queues and of the mux/demux system enables the asynchronous handling of multiple API calls, and its OO implementation allows implementing and specifying different technology implementing the message bus.
![Vim Adaptor northbound architecture](http://wiki.sonata-nfv.eu/images/e/e5/InfraAbstractSoftwareArchNorth.png)

Call processors, which implement the common (VIM independent) processing aspects of procedures for the different API calls, act as a conceptual border between the two parts of the VIM adaptor. The lower part of the VIM adaptor is responsible for the actual interaction with the VIMs. Its architecture is sketched in follwing figure.

![Vim Adaptor southbound architecture](http://wiki.sonata-nfv.eu/images/c/c0/InfraAbstractSoftwareArchSouth.png)

Call processors can access the available VIMs using the Wrapper bay. It allows the retrieval and use of VIM Wrappers. The VIM wrappers expose an interface toward call processors, enabling service deployment and instance management, hiding the vendor specific procedures and clients.