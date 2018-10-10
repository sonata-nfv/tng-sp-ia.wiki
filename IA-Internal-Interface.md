# IA Internal Interface

The internal interface is necessary to connect the IA-NBI to the VIM/WIM Wrappers, like you can see in the [new architecture](https://github.com/sonata-nfv/tng-sp-ia/wiki/Architecture-Evolution#new-architecture) page.

To implement this a new exchange was created in the RabbitMQ adding the string "-ia" to the exchange name of the NBI (e.g.: "son-kernel" ato "son-kernel-ia"). In this exchange all the wrappers create a queue and bind the topics that are expect(e.g. "infrastructure.heat.#"), and the IA-NBI bind the topics "nbi.#".
The approach followed was change the topics received by the IA-NBI from north, add the wrapper name(should be unique) after string "infrastructure" (e.g. the topic for deploy in the heat wrapper change from "infrastructure.function.deploy" to 
"infrastructure.heat.function.deploy") and change the header field "reply_to" adding the string "nbi." in the begin. In the topics received from south, the IA-NBI remove the string "nbi." from the topic and process the message forwarding the correct topic to north.

The topics that IA-NBI send to VIM/WIM Wrappers are the following (the content are the same received):
* `infrastructure.{wrapper name}.management.compute.list`: [List Compute VIM](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#list-compute-vim)
* `infrastructure.{wrapper name}.service.prepare`: [Prepare NFVI for service deployment](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#prepare-nfvi-for-service-deployment)
* `infrastructure.{wrapper name}.function.deploy`: [Deploy a VNF instance for a Service](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#deploy-a-vnf-instance-for-a-service)
* `infrastructure.{wrapper name}.service.chain.configure`: [Configure intra-PoP chaining](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#configure-intra-pop-chaining)
* `infrastructure.{wrapper name}.chain.deconfigure`: [Deconfigure intra-PoP chaining](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#deconfigure-intra-pop-chaining)
* `infrastructure.{wrapper name}.function.remove`: [Remove a VNF instance for a Service](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#remove-a-vnf-instance-for-a-service)
* `infrastructure.{wrapper name}.service.remove`: [Remove Service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#remove-service-instance)
* `infrastructure.{wrapper name}.service.wan.configure`: [Configure WAN for service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#configure-wan-for-service-instance)
* `infrastructure.{wrapper name}.service.wan.deconfigure`: [Deconfigure WAN for service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/API-Reference#deconfigure-wan-for-service-instance)

In the momment the wrappers names that are configured are: 
* Vim Wrappers: heat, mock and ovs
* Wim Wrappers: vtn and mock