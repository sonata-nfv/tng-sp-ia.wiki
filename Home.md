# Infrastructure Abstraction

The tng-sp-ia repository is the evolution of the Infrastructure Abstraction (IA) component, replacing the old [son-sp-infrabstract](https://github.com/sonata-nfv/son-sp-infrabstract) repository.

## Refactoring Motivations

The old IA internal architecture was based in a specialization approach, where new VIMs or WIMs can be added by extending the respective Abstract Class. For example, to add the Openstack/HEAT VIM, the respective HEAT_VIM Class must be implemented by coding the particular infrastructure interactions using the HEAT service. The same if you want to add the OpenDayLigth/VTN WIM, which will require the extension on the WIM Abstract Class.

Although this approach seems modular, it actually locks the developers to a particular language: Java in this particular case. In addition, Java is today decreasing inn popularity and at the same time it has knows issues regarding memory consumption, in particular running in docker containers. On the other hand, every time a small change is made on any module, the whole components has to be compiled, tested and containerized (DevOps), which is highly inefficient. In addition, if different players contribute for different modules, it can be difficult to manage with a single code repository.

Considering all those reasons, it was decided to perform a IA refactoring IA, in order to fix these issues.

2 VIMs, WIMs

Java 




as plug-ins. Add a new plug-in means 


## Infrastructure Abstraction Evolution

work in progress

