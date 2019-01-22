The QoS (Quality of Service) is an important feature in the 5G Tango. In the IA Wrappers, we evaluated this features for the HEAT Wrapper.

## [Supported QoS rule types](https://docs.openstack.org/neutron/rocky/admin/config-qos.html)

The openstack support the following QoS rule types:
* `bandwidth_limit`: Bandwidth limitations on networks, ports or floating IPs;
* `dscp_marking`: Marking network traffic with a DSCP value;
* `minimum_bandwidth`: Minimum bandwidth constraints on certain types of traffic.

The following table shows the Networking back ends, QoS supported rules, and traffic directions (from the VM point of view).

| Rule \ back end | Open vSwitch \ Linux bridge | SR-IOV |
| --- | --- | --- |
| Bandwidth limit | Egress \ Ingress | Egress |
| Minimum bandwidth | . | Egress |
| DSCP marking | Egress | . |

`Note:` A policy with a minimum bandwidth ensures best efforts are made to provide no less than the specified bandwidth to each port on which the rule is applied. However, as this feature is not yet integrated with the Compute scheduler, minimum bandwidth cannot be guaranteed.

## [SR-IOV](https://docs.openstack.org/neutron/rocky/admin/config-sriov.html)

PCI-SIG Single Root I/O Virtualization and Sharing (SR-IOV) functionality is available in OpenStack since the Juno release. The SR-IOV specification defines a standardized mechanism to virtualize PCIe devices. This mechanism can virtualize a single PCIe Ethernet controller to appear as multiple PCIe devices. Each device can be directly assigned to an instance, bypassing the hypervisor and virtual switch layer. As a result, users are able to achieve low latency and near-line wire speed.

### Supported Ethernet controllers

The Ethernet controllers must support SR-IOV with rate features.

`Note:` The following manufacturers are known to have controllers with this features: Intel, Mellanox and QLogic.

### [SR-IOV Limitations](https://docs.openstack.org/neutron/rocky/admin/config-sriov.html#known-limitations)
* When using Quality of Service (QoS), max_burst_kbps (burst over max_kbps) is not supported. In addition, max_kbps is rounded to Mbps.
* Security groups are not supported when using SR-IOV, thus, the firewall driver must be disabled.
* SR-IOV is not integrated into the OpenStack Dashboard (horizon). Users must use the CLI or API to configure SR-IOV interfaces.
* Live migration is not supported for instances with SR-IOV ports.

## [HOT Template](https://docs.openstack.org/heat/rocky/template_guide/openstack.html)

The hot template have the possibility to create the policies and the rules, but limited to administrators only.
The current release of openstack (Rocky) has the limitation of the creation of rule for minimum_bandwidth not supported.
The QoS Policy can be assigned to neutron ports or networks.

# Heat Implementation

Regarding this feature,the project was decided to provide support for the rules bandwidth_limit and minimum_bandwidth. The rule dscp_marking was considered out of scope.
To bypass the problem of admin creation only for the QoS policies and rules. The openstack owner/admin needs to create them a priori (like the flavors), and the wrapper will choose the QoS policy wich have the features more close to the requirements in the VNFD (similar to the flavor choose).
The QoS policy is assigned to the neutron port, when this appears in the VNFD CPs, or to the neutron network, when this appears in the VNFD/NSD VLs.

`Note1:` For use the minimum_bandwidth, the network needs to be a provider network of a sr-iov ethernet interface. This requires changes in the implementation.

The QoS can be specified in the NSD/VNFD by QoS Policy name, or by requirements.

Next you can see a excerpt of a VNFD, with these examples for CPs:
```yaml
virtual_deployment_units:
...
  connection_points:
  - id: eth0
    qos: bw-limiter
  ...
  - id: eth1
    qos_requirements:
      bandwidth_limit:
        bandwidth: 2
        bandwidth_unit: Mbps
      minimum_bandwidth:
        bandwidth: 0
        bandwidth_unit: kbps
   ...
```
Next you can see a excerpt of a VNFD/NSD, with these examples for VLs:
```yaml
virtual_links:
- id: input
  qos: bw-limiter
  ...
- id: output
  qos_requirements:
    bandwidth_limit:
      bandwidth: 2
      bandwidth_unit: Mbps
    minimum_bandwidth:
      bandwidth: 0
      bandwidth_unit: kbps
  ...
```