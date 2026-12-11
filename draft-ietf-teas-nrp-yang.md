---
title: "YANG Data Models for Network Resource Partitions (NRPs)"
abbrev: "NRPs YANG"
docname: draft-ietf-teas-nrp-yang-latest
category: std
submissiontype: IETF
number:
date:
consensus: true
v: 3
ipr: trust200902
area: "Routing"
workgroup: "Traffic Engineering Architecture and Signaling"
keyword:
  - Network Slice
  - Network Resource Partition
  - NRP
  - YANG
venue:
  group: "Traffic Engineering Architecture and Signaling"
  type: "Working Group"
  mail: "teas@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/teas/"

author:
  - name: Bo Wu
    org: Huawei Technologies
    city: Nanjing
    country: China
    email: lana.wubo@huawei.com

  - name: Dhruv Dhody
    org: Huawei Technologies
    country: India
    email: dhruv.ietf@gmail.com

  - name: Vishnu Pavan Beeram
    org: Juniper Networks
    email: vbeeram@juniper.net

  - name: Tarek Saad
    org: Cisco Systems
    email: tsaad.net@gmail.com

  - name: Shaofu Peng
    org: ZTE Corporation
    email: peng.shaofu@zte.com.cn

contributor:
  -
    name: Xufeng Liu
    org: IBM Corporation
    email: xufeng.liu.ietf@gmail.com
  -
    name: Mohamed Boucadair
    org: Orange
    email: mohamed.boucadair@orange.com
  -
    name: Daniele Ceccarelli
  -
    name: Bin Wen
    org: Comcast
    email: Bin_Wen@:comcast.com
  -
    name: Ran Chen
    org: ZTE Corporation
    email: chen.ran@zte.com.cn
  -
    name: Luis M. Contreras
    org: Telefonica
    email: luismiguel.contrerasmurillo@telefonica.com
  -
    name: Ying Cheng
    org: China Unicom
    email: chengying10@chinaunicom.cn
  -
    name: Liyan Gong
    org: China Mobile
    email: gongliyan@chinamobile.com

normative:

informative:

---

--- abstract

RFC 9543 describes a framework for Network Slices in networks built
from IETF technologies.  In this framework, the network resource
partition (NRP) is introduced as a collection of network resources
allocated from the underlay network to carry a specific set of
Network Slice Service traffic and meet specific Service Level
Objective (SLO) and Service Level Expectation (SLE) characteristics.

This document defines two YANG data models for Network Resource
Partitions (NRPs): a network-level model for policy configuration by
a Network Slice Controller, and a device-level model for
configuration of individual network elements.  These models enable
automated provisioning of NRPs in IP/MPLS and Segment Routing (SR)
networks, supporting scalable realization of RFC 9543 Network Slice
Services.

--- middle

# Introduction

{{!RFC9543}} describes a framework for Network Slices in networks built
from IETF technologies.  As specified in Section 7.4 of {{!RFC9543}}, an
NRP is a collection of resources identified in the underlay network
to support the RFC 9543 Network Slice Service to meet the slice
Service Level Objectives (SLOs) and Service Level Expectations (SLEs)
characteristics and network scalability.  This document follows the
Network Slice Service defined in {{!RFC9543}}, and all references to
"Network Slice" refer to that same context.

Considering the NRPs realizations in IP/MPLS and Segment Routing (SR)
networks, {{?I-D.ietf-teas-ns-ip-mpls}} and
{{?I-D.ietf-teas-nrp-scalability}} describe NRP mechanisms of control
plane, data plane, and management plane to provide specific
forwarding treatment (scheduling, drop policy, resource usage) to the
Slice Service packets associated with an NRP.  Specifically, for
instantiation of the device-specific and network wide NRPs,
Section 3.5 of {{?I-D.ietf-teas-ns-ip-mpls}} introduces the construct of
NRP Policy.

Based on these descriptions of NRP, this document defines two YANG
modules:

* ietf-nrp: A network-level model used by a Network Slice Controller
  (NSC) (defined in Section 6.3 of {{!RFC9543}}) to manage NRP instances
  for Network Slice Service realizations.  This is a network
  configuration model according to the YANG model classification of
  {{?RFC8309}}.

* ietf-nrp-device: A device-level model used by a network controller
  to set NRP parameters on an individual device, including device-
  specific interface configurations.  This is a device configuration
  model by the classification.

The NRPs models conform to the Network Management Datastore
Architecture (NMDA) {{!RFC8342}} and are designed to support both
configuration and operational state retrieval.

# Conventions and Definitions

{::boilerplate bcp14}

The following terms are defined in {{!RFC6241}}, {{!RFC7950}}, and
{{!RFC8345}} and are used in this specification:

* configuration data

* state data

* augment

* data model

* data node

* network topology

The terminology for describing YANG data models is found in
{{!RFC7950}}.  The tree diagram used in this document follows the
notation defined in {{!RFC8340}}.

Additionally, this document uses the following terms:

Network Resource Partition (NRP):
: A collection of network resources allocated from the underlay
  network to support one or more RFC 9543 Network Slice Services,
  meeting specific SLO/SLE requirements.  Defined in Section 7.1 of
  {{!RFC9543}}.

NRP Policy:
: A configuration construct that specifies the rules for creating and
  maintaining an NRP, including resource allocation, selector
  identification, and topology association.

NRP Instance:
: The operational realization of an NRP Policy on network devices,
  representing the actual allocated resources and configured
  forwarding behaviors.

NRP Selector ID:
: A data plane identifier used by network devices to classify packets
  belonging to a specific NRP and apply the corresponding forwarding
  treatment.

PHB Profile:
: A named set of Per-Hop Behavior parameters that define the
  forwarding treatment (e.g., scheduling, drop policy) for packets
  associated with an NRP.  Profiles are locally defined by the network
  operator.

NRP-Enabled Device:
: A network element that supports NRP data plane identification and
  resource partitioning mechanisms.

Network Slice Controller (NSC):
: A functional component responsible for translating Network Slice
  Service requests into network configuration, including NRP
  management.  Defined in Section 6.3 of {{!RFC9543}}.

# NRP Data Models

## Models Usage

As defined in Section 7.1 of {{!RFC9543}}, the Network Slice Controller
(NSC) can determine which specific connectivity constructs from one
or more slices could be grouped together upon Slice Service requests.
This could be based on a specific set of SLOs and SLEs, or on any
administrative or operational policy.  The NSC can further map these
connectivity constructs onto an NRP.  It also constructs and
distributes the network wide consistent NRP model to the relevant
controllers, and in turn the controllers distribute the NRP device
model to the NRP-enabled devices in the underlay network. {{fig-arch}}
shows the interfaces to which the two models are applied.

~~~~ aasvg
+------------------------------------------+
| Customer higher-level operation system   |
+------------------------------------------+
                    A
                    | Network Slice Service Interface
                    V
+------------------------------------------+
|    IETF Network Slice Controller (NSC)   |
+------------------------------------------+
                    A
                    | Network Configuration Interface
                    |  (e.g.,NRP Model)
                    V
+------------------------------------------+
|           Network Controller(s)          |
+------------------------------------------+
                    A
                    | Device Configuration Interface
                    |  (e.g.,NRP Device Model)
                    V
+-----------------------------------------------+
|                 Underlay Network              |
+-----------------------------------------------+
~~~~
{: #fig-arch title="Models and Interfaces"}

The general operations of NRPs are as follows:

* NRPs instantiation: Depending on the Slice Service types, network
  resources status, and also the operator's policies, there can be at
  least two approaches.  One method is to create an NRP instance
  before the network controller processes a Network Slice Service
  request.  Another one is that the network controller may decide
  creating an NRP instance while implementing the Network Slice
  Service request.

* NRPs modification: When the capacity of an existing NRP link is
  close to maximum capacity, the bandwidth of the link could be
  increased.  And when an NRP links or nodes resources are
  insufficient, new NRP links and nodes could be added.

* NRPs Deletion: If an NSC determines that no Slice Service is using
  an NRP, the NSC can delete the NRP instance.  Another example is
  when it is necessary to merge NRPs.

* NRPs Monitoring: The NSC can use the NRPs model to track and
  monitor NRPs resource status and usage.

## NRPs Instantiation

An NRP Policy is a configuration construct that specifies the rules
for creating and maintaining a Network Resource Partition.  It
defines how network resources are allocated, how traffic is
identified, which topology is used, and what forwarding treatment is
applied.  These rules apply to both device-level and network-level
configurations.

An NRP Policy includes the following key components:

1. Topology customization rules: Determine the set of nodes, links,
   and network functions that belong to the NRP.

2. Data plane rules: Specify the NRP selector ID, QoS profiles, and
   bandwidth reservations for traffic identification and forwarding
   treatment.

3. Control plane rules: Define resource reservation, resource
   sharing, reservation preferences policy, etc.

NRP Policies support three resource partition modes:

1. Data Plane Partition: Physical network resources (e.g.,
   bandwidth) are partitioned on network devices.  Devices enable
   NRP data plane mechanisms to apply Per-Hop Behavior (PHB) to
   packets.

2. Control Plane Partition: Resource reservation state for each NRP
   is maintained in NRP-aware TE devices or network controllers,
   without physical resource isolation.

3. Hybrid Partition: Combines both data plane and control plane
   partitioning for full resource isolation and stateful management.
{: type="a"}

All modes require NRP topology specification.  Modes (a) and (c)
require NRP selector identification for packet classification.  Modes
(b) and (c) require distributed or centralized resource reservation
management.  When IGP routing is used with mode (c), NRP-aware IGP
extensions may be employed for scalability.

For further implementation considerations, the concepts align with
the NRP mechanisms described in {{?I-D.ietf-teas-ns-ip-mpls}} and
{{?I-D.ietf-teas-nrp-scalability}}.

The high-level model structure of NRP policy as modeled in this
document is shown in {{fig-structure}}:

~~~
module: ietf-nrp
  augment /nw:networks:
    +--rw nrp-policies
       +--rw qos-profiles
       |  +--rw phb-profile-identifier* [id]
       |        ...
       +--rw nrp-policy* [name]
          +--rw name                    string
          +--rw nrp-id?                 uint32
          +--rw mode?                   identityref
          +--rw resource-reservation
          |     ...
          +--rw selector-id
          |     ...
          +--rw phb-profile?            leafref
          +--rw topology
                ...
~~~
{: #fig-structure title="NRP Policy Subtree High-Level Structure"}

The "networks" container from the "ietf-network" module {{!RFC8345}}
provides a placeholder for an inventory of nodes in the network.
This container is augmented to include a set of NRP policies.

The "qos-profiles" container provides a list of PHB policy profile
entries.  Each of these entries can be referenced by one or more
NRPs.  A "phb-profile-identifier" entry can have a reference to a
standard PHB profile available on the device or the network
controller.

The "nrp-policies" container includes a list of NRP policies.  Each
"nrp-policy" entry is identified by a name and holds the set of
attributes needed to instantiate an NRP.

The description of the "nrp-policies" data nodes are as follows, and
the other key elements of each nrp-policy entry are discussed in the
following sub-sections.

* "nrp-id": Is an identifier that is used to uniquely identify an
  NRP instance within an NSC network scope, which is created by the
  enforcement of the "nrp-policy".

* "mode": Refers to control plane partition, data plane partition,
  or hybrid partition.

### Resource Reservation

The "resource-reservation" container specifies bidirectional
bandwidth allocation for an NRP, expressed as either an absolute
value or a percentage of link capacity.  While currently limited to
bandwidth, the container is designed to accommodate future extensions
such as resource sharing or protection mechanisms described in
{{?I-D.ietf-teas-ns-ip-mpls}}.

The bandwidth reservation specified at the policy level serves as a
default for all links in the NRP topology.  This can be overridden by
link-specific configuration in the "nrp-topology" container
(Section 3.2.4).

~~~
+--rw resource-reservation
  +--rw (max-bw-type)?
     +--:(bw-value)
     |  +--rw maximum-bandwidth?           uint64
     +--:(bw-percentage)
        +--rw maximum-bandwidth-percent?   rt-types:percentage
~~~
{: #fig-resv title="NRP Resource Reservation YANG Subtree Structure"}

### NRP Selector Identifier (NRP Selector ID)

The NRP selector ID defines data plane encapsulation types and values
used to identify NRP-specific network resources.  The configuration
can be overridden by link-specific "selector-id" configuration in
"nrp-topology" (Section 3.2.4).

Implementations MUST support at least one selector type in the NRP
model of data plane partition or hybrid partition.  Multiple selector
types MAY be configured to support heterogeneous network
environments.  Selector ID values MUST be unique within the network
scope where the NRP operates.

When the "selector" feature is supported, the selector-id can be
configured using one or more of the following types:

IPv4-derived:
: Uses destination IPv4 prefixes to identify NRP traffic.  Suitable
  for networks where NRPs are aligned with IP addressing.

IPv6:
: Provides three sub-options:

  - Dedicated: Uses a value in the IPv6 Hop-by-Hop extension header as
    specified in {{?I-D.ietf-6man-enhanced-vpn-vtn-id}}.

  - SRv6-derived: Uses SRv6 SIDs where the SID structure encodes the
    NRP identifier, per {{?I-D.ietf-spring-sr-for-enhanced-vpn}}.

  - IPv6-destination-derived: Uses destination IPv6 prefixes, similar
    to IPv4-derived.

MPLS:
: Supports two encoding mechanisms:

  - In-Stack MPLS Network Action (MNA): Embeds the selector in the MPLS
    label stack using the format defined in
    {{?I-D.ietf-mpls-mna-nrp-selector}}.  Supports 13-bit (NRPS13) or
    20-bit (NRPS20/ENRPS20) encodings.

  - Post-Stack (PSD): Uses a dedicated post-stack label per
    {{?I-D.ietf-mpls-mna-psd-nrp-selector}}.

ACL-based:
: References standard ACLs to match NRP traffic.  Provides flexibility
  for complex classification rules but may have higher processing
  overhead.

~~~
+--rw selector-id
|  +--rw ipv4-derived {ipv4-selector}?
|  |  +--rw destination-prefix*   inet:ipv4-prefix
|  +--rw ipv6
|  |       {ipv6-hbh-selector or srv6-selector or
   ipv6-destination-selector}?
|  |  +--rw (selector-type)?
|  |     +--:(dedicated) {ipv6-hbh-selector}?
|  |     |  +--rw ipv6-hbh-eh?          uint32
|  |     +--:(srv6-derived) {srv6-selector}?
|  |     |  +--rw srv6-sid*             srv6-types:srv6-sid
|  |     +--:(ipv6-destination-derived)
|  |              {ipv6-destination-selector}?
|  |        +--rw destination-prefix*   inet:ipv6-prefix
|  +--rw mpls
|  |       {mpls-mna-selector or mpls-post-stack-selector}?
|  |  +--rw (mpls-encapsulation)?
|  |     +--:(mna-in-stack) {mpls-mna-selector}?
|  |     |  +--rw in-stack-identifier?     uint32
|  |     |  +--rw identifier-format?       enumeration
|  |     +--:(post-stack) {mpls-post-stack-selector}?
|  |        +--rw post-stack-identifier?   uint32
|  +--rw acl-ref*        acl-ref {acl-selector}?
~~~
{: #fig-selector title="NRP Selector ID YANG Subtree Structure"}

### Per-Hop Behavior (PHB)

Per-Hop Behavior (PHB) defines the forwarding treatment for packets
belonging to an NRP, including bandwidth control, congestion control,
and scheduling priority (e.g., Section 3.4 of {{?RFC3644}}).  The PHB
profile and NRP selector are paired mechanisms: the selector
classifies packets, and the referenced PHB profile applies the
corresponding forwarding behavior.  Profile contents are
implementation-specific and may include standard IETF PHBs (e.g.,
"Assured Forwarding (AF)", "Expedited Forwarding (EF)") or customized
local policies (e.g., "High", "Low", "Standard").

The phb-profile configured at the NRP policy level serves as the
default for the entire NRP topology.  This may be overridden by link-
specific PHB configuration in the topology container
(Section 3.2.4).

~~~
+--rw phb-profile?            leafref
~~~
{: #fig-phb title="PHB YANG Subtree Structure"}

### NRP Topology

"nrp-topology" defines a customized NRP topology used for an NRP.

When an NRP supports IGP routing, the topology of the NRP must be
congruent with an IGP instance.  The topology used for IGP route
computation and forwarding can be derived using Multi-Topology
Routing (MTR) {{!RFC4915}}, {{!RFC5120}}, and
{{?I-D.ietf-lsr-isis-sr-vtn-mt}} or Flex-algo {{?RFC9350}}.

{{fig-igp}} shows an example of NRP-1 enabling "igp-congruent", which
indicates that this NRP instance uses the same IGP topology with the
specified "multi-topology-id" or "algo-id".  NRP-1 has different link
resource attributes from those of the IGP, but shares the same nodes
and termination points (TPs) of the IGP topology.

~~~~ aasvg
                          # O #### O #### O
                        #  #      #      #
                       O   #      #      #
                        #  #      #      #
                         # O #### O #### O
                                 NRP-1

                                  ||
                                  vv
                            O-----O-----O
                          / |     |     |
                         O  |     |     |
                          \ |     |     |
                            O-----O-----O
                        IGP Topology (MT or Flex-algo)
     Legend

     O     Virtual node
     ---   IGP links
     ###   Virtual links with a set of reserved resources
~~~~
{: #fig-igp title="IGP Congruency Example"}

The "selection" container consists of a list of select subset of
links of an underlay topology or a pre-built topology.

The "filter" container consists of a list of filters where each entry
references a topology filter {{?I-D.ietf-teas-yang-topology-filter}}.
The topological elements that satisfy the membership criteria may
override the default "resource-reservation" and "selector-id"
specific nodes.

~~~
+--rw topology
    +--rw igp-congruent!
    |  +--rw multi-topology-id?   uint32
    |  +--rw algo-id?             uint32
    |  +--rw sharing?             boolean
    +--rw (topology-type)?
       +--:(selection)
       |  +--rw select
       |     +--rw topology-group* [group-id]
       |        +--rw group-id                string
       |        +--rw network-ref?
       |        |       -> /nw:networks/network/network-id
       |        +--rw link* [link-ref]
       |        |     ...
       |        +--rw resource-reservation
       |        |     ...
       |        +--rw link-partition-type?    identityref
       |        +--rw phb-profile?            leafref
       +--:(filter)
          +--rw filters
             +--rw filter* [filter-ref]
                +--rw filter-ref
                |       topo-filter-ref
                +--rw resource-reservation
                |     ...
                +--rw selector-id
                |     ...
                +--rw phb-profile?            leafref
~~~
{: #fig-topo title="NRP Topology YANG Subtree Structure"}

## NRPs Monitoring

The NRP model can be used to monitor the operational status and
resource usage of NRPs.

~~~
augment /nw:networks/nw:network/nw:network-types:
  +--rw nrp!
augment /nw:networks/nw:network/nw:node:
  +--ro (nrp-attachment-type)?
     +--:(single-nrp)
     |  +--ro nrp-node-attributes
     |     +--ro selector-id
     |        +--ro srv6?                srv6-types:srv6-sid
     |        +--ro mpls-nrp-selector?   uint32
     +--:(multi-nrp)
        +--ro node-nrp-list
           +--ro nrp* [nrp-id]
              +--ro nrp-id                 uint32
              +--ro nrp-node-attributes
                    ...
augment /nw:networks/nw:network/nt:link:
  +--ro (nrp-attachment-type)?
     +--:(single-nrp)
     |  +--ro nrp-link-attributes
     |     +--ro link-partition-type?   identityref
     |     +--ro bandwidth-value?       uint64
     |     +--ro selector-id
     |     |  +--ro srv6?                srv6-types:srv6-sid
     |     |  +--ro mpls-nrp-selector?   uint32
     |     +--ro statistics
     |        +--ro status
     |        |     ...
     |        +--ro one-way-available-bandwidth?   uint64
     |        +--ro one-way-utilized-bandwidth?    uint64
     |        +--ro one-way-min-delay?             uint32
     |        +--ro one-way-max-delay?             uint32
     |        +--ro one-way-delay-variation?       uint32
     |        +--ro one-way-packet-loss?           decimal64
     +--:(multi-nrp)
        +--ro link-nrp-list
           +--ro nrp* [nrp-id]
              +--ro nrp-id                 uint32
              +--ro nrp-link-attributes
                    ...
~~~
{: #fig-monitor title="NRPs Monitoring YANG Subtree Structure"}

## NRPs Device Model Description

The device-specific NRPs model is defined in module "ietf-nrp-device"
as shown in Section 5.

The NRP device YANG data model is only applicable to device
configuration and includes attributes such as QoS policies, resource
reservations, and NRP selector IDs.  Specifically, it adds interface-
specific attributes for cases where the QoS policies, NRP resources,
and NRP selector IDs of an interface differ from the global NRP
attributes of the device.

{{fig-device}} shows the tree diagram of the "ietf-nrp-device" YANG
 module.

~~~
module: ietf-nrp-device
  +--rw nrp-policies
     +--rw qos-profiles
     |  +--rw phb-profile-identifier* [id]
     |     +--rw id    string
     +--rw nrp-policy* [name]
        +--rw name                    string
        +--rw nrp-id                  uint32
        +--rw resource-reservation
        |  +--rw (max-bw-type)?
        |        ...
        +--rw selector-id
        |  +--rw ipv4-derived {ipv4-selector}?
        |  |     ...
        |  +--rw ipv6
        |  |       {ipv6-hbh-selector or srv6-selector or
   ipv6-destination-selector}?
        |  |     ...
        |  +--rw mpls
        |  |       {mpls-mna-selector or mpls-post-stack-selector}?
        |  |     ...
        |  +--rw acl-ref*        acl-ref {acl-selector}?
        +--rw phb-profile?            leafref
        +--rw igp-congruent!
        |  +--rw multi-topology-id?   uint32
        |  +--rw algo-id?             uint32
        |  +--rw sharing?             boolean
        +--rw interfaces
           +--rw interface* [interface]
                 ...
~~~
{: #fig-device title="NRPs Device YANG Subtree High-Level Structure"}

# NRPs YANG Module

The "ietf-nrp" module uses types defined in {{!RFC8345}},
{{!RFC8294}}, {{!RFC8776}}, {{!RFC9911}}, {{!RFC8519}}, {{!RFC9181}},
{{!I-D.ietf-spring-srv6-yang-base}}, and
{{!I-D.ietf-teas-yang-topology-filter}}.

~~~~ yang
{::include yang/ietf-nrp.yang}
~~~~
{: #fig-ni-yang title="NRP YANG Module"
sourcecode-markers="true" sourcecode-name="ietf-nrp@2026-12-04.yang"}

# NRPs Device YANG Module

The NRP YANG module for devices ("ietf-nrp-device") reuses the qos
policy, "resource-reservation", "selector-id" grouping defined in
Section 4, and adds interface-specific NRP attributes.

The device NRPs YANG module also imports the following module(s):
ietf-interfaces defined in {{!RFC8343}}.

~~~~ yang
{::include yang/ietf-nrp-device.yang}
~~~~
{: #fig-ni-device-yang title="NRP Device YANG Module"
sourcecode-markers="true" sourcecode-name="ietf-nrp-device@2026-12-04.yang"}


# Scalability Considerations

{{?I-D.ietf-teas-nrp-scalability}} analyzes the scalability
considerations of the control plane and data plane in the NRPs
deployment.  This section complements some scalability considerations
with the model and the possible implications on deployment or
implementation.

As discussed in Section 2 of {{?I-D.ietf-teas-nrp-scalability}}, the
number of Network Resource Partitions (NRPs) required depends on the
deployment scenario: multi-service networks typically need around ten
NRPs, whereas industrial-vertical and cloud-network expansions can
require hundreds to thousands of NRPs to support correspondingly
large numbers of Network Slices.  Compared to a single NRP, all these
numbers of NRPs pose challenges for management and operations,
including NRP planning, provisioning, monitoring, and Network Slice
Service provisioning and assurance based on NRPs.  Section 3 of
{{?I-D.ietf-teas-ns-ip-mpls}} describes the detailed realization process
of multiple NRPs.

For better scalability, the NRP YANG model design considers the
following aspects:

* Planning: A reusable "qos-profile" groups Service-Level Objectives
  (SLOs) once and applies them to any NRP, guaranteeing consistent
  QoS policy across the domain while eliminating per-NRP
  duplication.  "filter/selection" enables multiple NRPs to share a
  common topology, confining per-NRP state to the differences rather
  than replicating the entire topology.  Network operators should
  create new NRPs only when strict resource isolation is required,
  ensuring that network-wide resources remain efficiently utilized.

* Provisioning: The network controller, not the Network Slice
  Controller (NSC), is responsible for the actual resource
  allocation of NRPs on devices.  It assigns NRPs to the relevant
  interfaces, reserve the bandwidth, and set data-plane selector
  IDs.  NSC conveys the intent through the NRP network model,
  specifically via the "nrp-policy", and the network controller then
  realize the requested allocation.  And for data-plane selector
  IDs, Section 5.2 of {{?I-D.ietf-teas-nrp-scalability}} recommends
  selecting a data-plane mechanism that minimizes per-NRP
  configuration.  A dedicated IPv6 selector identifier is one
  example that achieves this objective.

* Monitoring: The model supports two complementary monitoring
  approaches:

  - Per-NRP view: Operational state scoped to a single "nrp-id",
    letting the controller present the logical network dedicated to
    that NRP.

  - Network-wide view: An extension of the RFC 8345 topology model
    that exposes the mapping between the underlay network and all
    associated NRPs, including per-node and per-link NRP status.

# Security Considerations

This section is modeled after the template described in Section 3.7.1
of {{?RFC9907}}.

The "ietf-nrp" and "ietf-nrp-device" YANG modules define data models
that are designed to be accessed via YANG-based management protocols,
such as the Network Configuration Protocol (NETCONF) {{!RFC6241}} and
RESTCONF {{?RFC8040}}.  These YANG-based management protocols (1) have
to use a secure transport layer (e.g., Secure Shell (SSH)
{{?RFC4252}}, TLS {{?RFC8446}}, and QUIC {{?RFC9000}}) and (2) have to
use mutual authentication.

The Network Configuration Access Control Model (NACM) {{!RFC8341}}
provides the means to restrict access for particular NETCONF or
RESTCONF users to a preconfigured subset of all available NETCONF or
RESTCONF protocol operations and content.

There are a number of data nodes defined in this YANG model that are
writable/creatable/deletable (i.e., config true, which is the
default).  These data nodes may be considered sensitive or vulnerable
in some network environments.  Write operations (e.g., edit-config)
to these data nodes without proper protection can have a negative
effect on network operations.  The following subtrees and data nodes
have particular sensitivities/vulnerabilities:

nrp-policies:
: Unauthorized creation or modification of NRP policies can allocate
  excessive network resources (bandwidth, buffers, forwarding
  entries), causing denial of service to other services.
  Implementations MUST enforce resource limits and validate quota
  constraints before applying NRP configurations.  NETCONF access
  control SHOULD restrict NRP policy creation to authorized network-
  admin roles only.

selector-id and phb-profile:
: Misconfiguration of NRP selector IDs or PHB profiles may cause
  traffic to be forwarded on the wrong NRP, violating isolation
  guarantees and SLOs.  Implementations MUST validate selector ID
  uniqueness within the network scope and prevent overlapping PHB
  configurations that could create ambiguous forwarding rules.

topology:
: Modification of NRP topology (links, nodes, filters) could reroute
  traffic through unintended paths, bypassing security policies or
  causing congestion.  Operators MUST apply access controls to
  topology modifications and audit all changes.  The model's
  operational state SHOULD be monitored to detect unauthorized
  topology alterations.

The entries in the nodes above include the whole network
configurations corresponding with the NRP, and indirectly create or
modify the PE or P device configurations.  Unexpected changes to
these entries could lead to service disruption and/or network
misbehavior.

Some of the readable data nodes in this YANG module may be considered
sensitive or vulnerable in some network environments.  It is thus
important to control read access (e.g., via get, get-config, or
notification) to these data nodes.  Specifically, the following
subtrees and data nodes have particular sensitivities/
vulnerabilities:

Sensitive Data Exposure:
: Operational state data (e.g., utilized bandwidth, delay statistics)
  may reveal sensitive information about network load and customer
  traffic patterns.  Access to operational state SHOULD be restricted
  using NACM rules, limiting visibility to authorized monitoring
  systems.

# IANA Considerations

IANA is requested to register the following URIs in the "ns"
registry within the "IETF XML Registry" group {{!RFC3688}}:

~~~
URI: urn:ietf:params:xml:ns:yang:ietf-nrp
Registrant Contact: The IESG.
XML: N/A, the requested URI is an XML namespace.

URI: urn:ietf:params:xml:ns:yang:ietf-nrp-device
Registrant Contact: The IESG.
XML: N/A, the requested URI is an XML namespace.
~~~

IANA is requested to register the following YANG modules in the "YANG
Module Names" registry {{!RFC6020}} within the "YANG Parameters"
registry group.

~~~
Name: ietf-nrp
Maintained by IANA?  N
Namespace: urn:ietf:params:xml:ns:yang:ietf-nrp
Prefix: nrp
Reference: RFC XXXX

Name: ietf-nrp-device
Maintained by IANA?  N
Namespace: urn:ietf:params:xml:ns:yang:ietf-nrp-device
Prefix: nrp-dev
Reference: RFC XXXX
~~~

# Acknowledgments

The authors would like to thank Krzysztof Szarkowicz, Jie Dong, Qin
Wu, Yao Zhao, Zhenbing Li, Adrian Farrel, Tom Petch, Xuesong Geng,
Italo Busi, and many others for their helpful comments and
suggestions.



--- back

# Examples

This section provides example instance data trees in JSON encoding
{{!RFC7951}} for the NRP YANG models defined in this document.  The
examples illustrate four typical scenarios:

* Example 1: A network-level NRP policy with Hybrid Partition mode
  for low-latency services using SRv6 and Flex-Algo.

* Example 2: A network-level NRP policy with Control-Plane Partition
  mode for high-bandwidth services using topology filter.

* Example 3: A device-level NRP Policies with per-Interface
  configuration.

* Example 4: NRP operational state monitoring examples.  

{{fig-net}} shows an example of three nodes NRPs network: D1, D2, and
D3.

~~~
             +------------+                   +------------+
             |     D1     |                   |     D2     |
            /-\          /-\                 /-\          /-\
            | | 1-0-1    | |---------------->| | 2-1-1    | |
            | |    1-2-1 | |<----------------| |    2-0-1 | |
            \-/  1-3-1   \-/                 \-/  2-3-1   \-/
             |   /----\   |                   |   /----\   |
             +---|    |---+                   +---|    |---+
                 \----/                           \----/
                  |  |                             |  |
                  |  |                             |  |
                  |  |                             |  |
                  |  |       +------------+        |  |
                  |  |       |     D3     |        |  |
                  |  |      /-\          /-\       |  |
                  |  +----->| | 3-1-1    | |-------+  |
                  +---------| |    3-2-1 | |<---------+
                            \-/          \-/
                             |            |
                             +------------+
~~~
{: #fig-net title="Example of NRPs Network"}

## Network-Level NRP Policy with Hybrid Partition Example

{{fig-ex1}} shows an example of a hybrid NRP named "NRP1-Low-Latency".
It uses an SRv6 SID as the traffic selector and associates the NRP
with an IGP Flexible Algorithm (Algo 128) to compute low-latency
paths.

~~~~ json
{::include-fold ./yang/examples/nrp-hybrid-example.json}
~~~~
{: #fig-ex1 title="Example of a Message Body to Create a Hybrid NRP Policy"}

## Network-Level NRP Policy with Control-Plane Partition Example

{{fig-ex2}} shows a NRP policy named "NRP2-High-Bandwidth" with control
plane partition mode.  It relies on a topology filter to select a
subset of network links capable of supporting large bandwidth
reservations.  The topology filters is configured using "ietf-
topology-filter" defined in {{?I-D.ietf-teas-yang-topology-filter}}.

~~~~ json
{::include-fold ./yang/examples/nrp-cp-example.json}
~~~~
{: #fig-ex2 title="Example of a Message Body to Create Network-Level NRP Policy with Control-Plane Partition"}

## Device-Level NRP Policy Example

{{fig-ex3}} shows the configuration of two NRP policies on a router
using the "ietf-nrp-device" module.  The interfaces of the router are
configured using the "ietf-interfaces" module {{!RFC8343}}, and the
interface type is specified using the "iana-if-type" module
{{?RFC7224}}.  In this example, NRP-Premium-Service provides high-
priority service on interfaces GE0/0/0 and GE0/0/1, while NRP-
Standard-Service provides standard service on interface GE0/0/2.

~~~~ json
{::include-fold ./yang/examples/nrp-device-example.json}
~~~~
{: #fig-ex3 title="Example of a Message Body to Create Device NRP Policy"}

## NRP Operational State Monitoring Examples

This section provides example instance data illustrating the operational state monitoring structures defined in Section 3.3.
 Two complementary views are shown:

* Monitoring example 1: a single-NRP view, where a link carries exactly
 one NRP and its telemetry.
* Monitoring example 2: a multi-NRP view, where a link carries multiple
 NRPs and per-NRP telemetry.

The examples assume the telemetry values (available/used bandwidth, one-way delay,
 delay variation, packet loss) are representative samples that may be obtained by periodic polling
 or by YANG-Push subscriptions {{?RFC8641}}.

### Single-NRP View Example

{{fig-mon-single}} shows the operational state of link D1–D2,
 which is dedicated to a single NRP in data-plane partition mode
 with an SRv6 SID as the selector. The "statistics" container
 reports the current available/used bandwidth and one-way
 performance metrics.

~~~~ json
{::include-fold ./yang/examples/nrp-mon-single-example.json}
~~~~
{: #fig-mon-single title="Example of Single-NRP Operational State Monitoring Data"}

### Multi-NRP View Example

{{fig-mon-multi}} shows the operational state of link D1–D3,
 which is shared by two NRPs. NRP-1 is a data-plane partition
 using an MPLS NRP selector, while NRP-2 is a control-plane
 partition (hence no `selector-id` is present, consistent with
 the mode requirements in Section 3.2.2). Each NRP carries
 its own `statistics` container.

~~~~ json
{::include-fold ./yang/examples/nrp-mon-multi-example.json}
~~~~
{: #fig-mon-multi title="Example of Multi-NRP Operational State Monitoring Data"}

# NRPs YANG Module Tree

{{fig-tree-nrp}} shows the full tree diagram of the NRPs YANG model defined
in module "ietf-nrp.yang".

~~~~ ascii-art
{::include-fold ./yang/full-trees/ietf-nrp.tree}
~~~~
{: #fig-tree-nrp title="Full Tree of the ietf-nrp YANG Module"}

# NRPs Device YANG Module Tree

{{fig-tree-device}} shows the full tree diagram of the NRPs device YANG model
defined in module "ietf-nrp-device.yang".

~~~~ ascii-art
{::include-fold ./yang/full-trees/ietf-nrp-device.tree}
~~~~
{: #fig-tree-device title="Full Tree of the ietf-nrp-device YANG Module"}
