The new Infrastructure Abstraction architecture introduces an internal interface between the IA-NBI (NorthBound Interface) and the IA-Wrappers (VIM/WIM), as depicted in [new IA architecture](https://github.com/sonata-nfv/tng-sp-ia/wiki/Architecture-Evolution#new-architecture). This internal interface is message-based (RabbitMQ) and is very similar to the NorthBound Interface between the IA and the MANO Framework.

The IA internal interface is implemented in a new RabbitMQ "Exchange", in order to isolate the traffic from the external (SP) messages. This internal "Exchange" is named by appending the suffix "-ia" to the external "Exchange", i.e. for currently in use "son-kernel", it becomes "son-kernel-ia". In the internal "Exchange" all IA-Wrappers create a queue and bind to the topics they are interested to. Topics in the internal "Exchange" follow a similar namespace as in the external IA "Exchange", but they include the name of the IA-Wrapper (e.g. the "infrastructure.#" topics become "infrastructure.heat.#"). In the opposite direction, the IA-NBI binds topics in the format "**nbi**.#" to receive responses from the IA-Wappers in the internal "Exchange".

When the IA-NBI receives a message from NorthBound, it adds the IA-Wrapper name (unique). For example "infrastructure.function.deploy" becomes "infrastructure. **heat**.function.deploy". In addition, it changes the header field "reply_to", prepending it with "**nbi.**". As an example, the topic "infrastructure.management.compute.list" becomes "**nbi**.infrastructure.management.compute.list". In the opposite direction, when the IA-NBI receives a response from IA-Wrappers, it removes the "nbi." prefix from the topic and process the message by forwarding it to the outside via external "Exchange".

The topics that the IA-NBI send to IA Wrappers are the following:
* `infrastructure.{wrapper_name}.management.compute.list`: [List Compute VIM](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#list-compute-vim)
* `infrastructure.{wrapper_name}.service.network.create`: [Create Networks for service deployment](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#create-networks-for-service-deployment)
* `infrastructure.{wrapper_name}.service.network.delete`: [Delete Networks for service deployment](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#delete-networks-for-service-deployment)
* `infrastructure.{wrapper_name}.function.deploy`: [Deploy a VNF instance for a Service](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#deploy-a-vnf-instance-for-a-service)
* `infrastructure.{wrapper_name}.function.configure`: [Configure a VNF instance for a Service](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#configure-a-vnf-instance-for-a-service)
* `infrastructure.{wrapper_name}.service.chain.configure`: [Configure intra-PoP chaining](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#configure-intra-pop-chaining)
* `infrastructure.{wrapper_name}.chain.deconfigure`: [Deconfigure intra-PoP chaining](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#deconfigure-intra-pop-chaining)
* `infrastructure.{wrapper_name}.function.remove`: [Remove a VNF instance for a Service](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#remove-a-vnf-instance-for-a-service)
* `infrastructure.{wrapper_name}.service.remove`: [Remove Service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#remove-service-instance)
* `infrastructure.{wrapper_name}.service.wan.configure`: [Configure WAN for service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#configure-wan-for-service-instance)
* `infrastructure.{wrapper_name}.service.wan.deconfigure`: [Deconfigure WAN for service instance](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#deconfigure-wan-for-service-instance)

*Note: The messages content (body) is not changed by the IA-NBI, only the "reply-to" header is changed*

At this moment, the following IA-Wrappers names that are configured:
* Vim Wrappers: heat, mock, ovs, k8s and emu
* Wim Wrappers: vtn, mock, tapi and emu