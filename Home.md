# Infrastructure Abstraction

The tng-sp-ia repository is the evolution of the Infrastructure Abstraction (IA) component, replacing the old [son-sp-infrabstract](https://github.com/sonata-nfv/son-sp-infrabstract) repository.

## Refactoring Motivations

The old IA internal architecture was based in a specialization approach, where new VIMs or WIMs can be added by extending the respective Abstract Class. For example, to add the Openstack/HEAT VIM, the respective HEAT_VIM Class must be implemented by coding the particular infrastructure interactions using the HEAT service. The same if you want to add the OpenDayLigth/VTN WIM, which will require the extension on the WIM Abstract Class. The old IA was stored in a single repository and runs of top of 2 containers, 1 running all VIM modules and another running all WIM modules.

Although this approach seems modular, it has some problems:
 * Locks the developers to a particular programming language, Java, a language decreasing in popularity and with known issues regarding memory consumption, in particular running in docker containers;
* Every time a small change is made on any module, the whole components has to be compiled, tested and containerized (DevOps), which is highly inefficient;
* If different players contribute for different modules, it can be difficult to manage within a single code repository.

Considering all those reasons, it was decided to perform a IA refactoring IA, in order to fix them.

## Old Architecture
 
The Architecture of the old IA is depicted in the Figure below.




## Old Architecture
 

## Infrastructure Abstraction Evolution

work in progress

