---
coding: utf-8

title: AI Resource Discovery in Context

abbrev: AI Discovery Context
docname: draft-farrel-dawn-discovery-context-00
workgroup:
category: info
ipr: trust200902
stream: IETF

stand_alone: yes
pi: [toc, tocompact, tocindent, sortrefs, symrefs, compact]

area: INT
kw:
  - dawn
  - agents
  - search
  - capabilities

author:
  -
    ins: A. Farrel
    name: Adrian Farrel
    org: Old Dog Consulting
    country: UK
    email: adrian@olddog.co.uk
  -
    ins: J. Mozley
    name: Jim Mozley
    org: Infoblox
    country: USA
    email: jmozley@infoblox.com

--- abstract

The Discovery of Agents With Names (DAWN) working group focuses on how a
client can discover public properties of AI resources to facilitate subsequent
interactions such as selection, invocation, or communication.

A lot of discussion within the DAWN working group has been around how 
other phases of information exchange and lookup sit around the specific
discovery steps that are in scope for DAWN. 

This document provides a brief overview of the context of AI resource
discovery. It is intended as an anchor for further discussion. It is not
intended for adoption by any working group or later publication as an RFC.

This document makes no assumptions about implementation solutions and limits itself
to an abstract functional model.

--- middle

{: #sec-intro}
# Introduction

In order to understand the scope and purpose of the DAWN working group effort, 
it will be helpful to understand what we are calling "the broader discovery ecosystem."

Information must be registered to the discovery system, may be managed and updated,
can then be discovered by other AI agents. But the discoverable information must be
balanced as a compromise between too much detail which will overload the discovery 
process or be duplicative and thus cause maintenance issues, and too little
information which would make discovery suboptimal.

Initial searches (possibly in human language and intent-based) may rely on large
unstructured datasets. Additional detailed information may be retrieved or exchanged
following initial discovery, and this part of the process may also include negotiation
of capabilities.

In the end, this means that the "discovery ecosystem" can be broken down into a series of 
functions as set out in {{sec-lifecycle}}. These functions may overlap and, in some circumstances,
the information present in one function might obviate the need for another function.

From an implementation perspective, some of these functional components might be included 
within the same module, and it is possible that some elements might be achieved using the same
protocols. This document makes no assumptions about implementation solutions and limits itself
to an abstract functional model: frustrated engineers are invited to progress direct to solution
architectures and protocol specifications.

## Chicken and Egg

There are three approaches to cover the material in this document:

- Present and explain the functional step in the discovery ecosystem lifecycle
- Show the functional components and flow of control in a figure
- Explain the information elements that need to be stored or exchanged

This document includes all three approaches, but each approach depends on the other two, 
so it will be a matter of personal taste which the reader wants to see first.

{: #sec-terms}
## Terminology

This document uses the following terms as defined in {{!draft-farrel-dawn-terminology}}. 
Other terms are defined as they are used.

- Agent
- Agent Resource
- Attributes
- Capability
- Capability Exchange
- Discovered Entity
- Discovery
- Discovery Information
- Minimum Discovery Information (MDI)
- Minimum Viable Dataset (MVD)
- Property
- Registration
- Selection

{: #sec-lifecycle}
# Discovery Ecosystem Lifecycle

   *  Assignment of identity to an agent or agent resource that is
      to be discovered.

      Fundamental to how an agent or agent resource is identified, referenced, accessed,
      and authenticated is its formal identity. A number of identity systems have been
      proposed.

   *  Publication of information about the agent or agent resource to be discovered.

      An agent or agent resourse that is to be discovered must first publish information
      about itself. This information comprises the Minimum Discoverable Information and
      may be supplemented by descriptive and other data relevant to the agent resource.

      This information may be stored direct into a consolidated, public catalog or may be
      held in a local (perhaps organisational) catalog that has responsibility for further
      distribution of the information.

      Further, it is possible to consider placing detailed information about an agent or
      agent resource into a file that can be signed and retrieved (read) by authorised
      parties.

   *  Advertisement or discovery of the location of agent catalogs.

      In order that a catalog of agents and agent resources can be used, the location of
      the catalgo must be known by clients wishing to perform searches or discovery lookups.

   *  Search based on a formalised encoding of search criteria.

      The search phase may be based on natrual language, keywords, or may be intent-based. It
      could utilise AI tools to resolve search requests, or could perform simple matches on 
      the agent catalog. The result may be a single agent or tool, or may be a list of
      candidate matches.

      This step may be optional if the client already knows which AI resource it intends to use.

   *  Discovery lookup.

      Discovery lookup takes input that identifies an AI resource (called the Minimum Viable Dataset),
      and returns reachability information and potentially other key data.

      It is performed if the client does not already know the required information perhaps from
      the search response or from other means such as configuration or cached storage.

   *  Reading of additional information.

      Additional information may be important to allow the client to determine the suitability of 
      the selected AI resource and may present details of how the AI resource can be invoked, how
      it will perform, where it is located, and who manufactured it. This is too much information
      to be returned during discovery lookup, but that process might provide a pointer to an
      external file or other data source that can be read by the client.

   *  Capability exchange and negotiation.

      After initial communication has been established with the chosen AI resource, the agent protocol
      might be used so that the agent resource can announce futher details about its capabilities and
      to allow negotiation of behaviors.

{: #sec-flow}
# Flow of Control

{{fig-flow}} presents the flow of control for the component functions of
the discovery ecosystem that are described in {{sec-lifecycle}}. A brief
explanation is provided after the figure.
~~~~
 __________                 ______________                 __________ 
|          |               |              |               |          |
| Client/  |               | Agent Index  |               |  Agent   |
|  User /  |   Publish     |   Registry   |               | Resource |
|   Agent  |   Catalog     |              |               |          |
|          |   Location    |   ---------  |               |          |
|          |<--------------|  |  Agent  | |  Publication  |          |
|          |               |  | Catalog | |<--------------|          |
|          |   Search      |  |         | |               |          |
|          |-------------->|  |         | |               |          |
|          |<--------------|  |         | |               |          |
|          |  Search Rsp   |   ---------  |               |          |
|          |               |       |      |               |          |
|          |               | Registration |               |          |
|          |               |       |      |               |          |
|          |  Discovery    |       V      |               |          |
|          |   Lookup      |   ---------  |  Registration |          |
|          |-------------->|  | Agent   | |<--------------|          |
|          |<--------------|  | Registry| |               |          |
|          |  Lookup Rsp   |  |         | |               |          |
|          |               |   ---------  |               |          |
|          |               |              |               |          |
|          |                --------------                |          |
|          |                                              |          |
|          |                --------------                |          |
|          |   Read Caps   |              |  Publication  |          |
|          |-------------->| Capabilities |<--------------|          |
|          |<--------------|     File     |               |          |
|          |   Read Rsp    |              |               |          |
|          |                --------------                |          |
|          |                                              |          |
|          |           Agent-to-agent Bootstrap           |          |
|          |<-------------------------------------------->|          |
|          |                                              |          |
|          |         Agent-to-agent Communication         |          |
|          |<-------------------------------------------->|          |
|          |                                              |          |
 ----------                                                ---------- 
~~~~
{: #fig-flow title="Discovery Ecosystem Flow of Control" artwork-align="center"}

The flow starts at the agent resource on the right of the figure. It publishes its information to the agent
catalog and to a capabilities file if one is used. This step is called "Capability Exposure" in {{!draft-farrel-dawn-terminology}}.

Registration to the agent registry may be made direct by the agent resource or from the agent catalog.

The location of the agent catalog is advertised or discovered by other agents/users/clients. This step may form part of DAWN.

Any agent (on the left of the figure) can search the catalog to find a list of potential agent resources to communicate with. It may
cache the results, and selects one that it wishes to communicate with.

The agent then performs a discovery lookup to find the critical details necessary to communicate with the agent resource and the location of any
capabilities file that might exist for the agent resource. Again, the agent may cache the result. This step in the flow of control corresponds to 
DAWN.

The agent may read the capabilities file and decide to select a different agent resource, or to continue with the one first selected.

The agent then bootstraps its communications with the agent resource. This step may include an exchange of capabilities and potentially 
the negotiation of behaviors.

Finally, the agent is able to enter into full communication with the agent resource.

{: #sec-information}
# Information

This section outlines the different information stores that play a part in the AI agent discovery ecosystem.

   *  Wider web-style search database

      AI agents and tools may be searchable through web searches. That information can be collected from the AI resources or from the 
      organizations that operate them. It is likely that it will be stored and curated by specialist companies as is the case for
      web searches.

   *  Searchable catalog

      A searchable catalog specific to AI resources may be maintained at several levels. A catalog of AI resources may be maintained 
      internal to an organization for use by clients within that organization. An organization may choose to publish a catalog of 
      AI resources that can be accessed by external parties, and that catalog may be consolidated with catalogs from other organizations
      to produce a federated agent catalog.

   *  Regisred discoverable information (MDI)

      An entity registers a set of data to make it discoverable. The is at least the Minimum Discoverable Information (MDI), but may include 
      additional information that may be of interest to a discovering client.

   *  Lookup keys (MVD)

      When performing a lookup, the client must supply certain data that is used as a key into the catalog of registered AI resources. This
      Minimum Viable Dataset (MVD) is a subset of the MDI.

   *  Discovered information (Discovery Information)

      The discovered information (alternatively the Discovery Information) is the data returned by the discovery process when a lookup has been 
      successful. This is a subset of the MDI and may, for disambiguation and clarity, also include the MVD.

   *  Referenced readable additional information

      As previously mentioned, there may be a lot of useful information about an agent resources that a client would like to see, but which is
      far too detailed to put in a discovery lookup response. This can be addressed by providing a pointer in the lookup response or in the 
      capabilities exchange (see below) that leads the client to s data record that it can read. This may be something akin to the Manufacturer
      Usage Description (MUD) {{?RFC8520}}.

   *  Capabilities exchange and negotiation

      Further details about an AI resource or even about a particular instance of an AI resource can be exchanged in direct communications between
      the client and the agent resource. This may be looked on as a bootstrap to the communications and subsequent requests, and it is possible that
      the client, on receiving this information, utilizes parameter negotiation or even drops the AI resource.

{: #sec-iana}
# IANA Considerations

This document does not make any requests of IANA.

{: #sec-security}
# Security Considerations

TBD

{: #sec-privacy}
# Privacy Considerations

The information (see {{sec-information}}) exposed during the phases of the discovery ecosystem is largely pubic information, or at least
public within the scope of the system of AI agents and AI resources that are available for discovery. 

In the case that there are scoping limitations (for example, an enterprise has AI agents and AI resources that are only for use within
the enterprise's network) access control are important to ensure privacy so that external parties cannot discover what agents and resources
are available within the scoped environment.

It is also important to consider protecting users from the exposure of their searches and lookups as well as the acutal agents and resources
that they use. Thus, not only does the agent-to-agent protocol need to be protected to keep exchanges confidential, but the search and lookup
protocols need to be kept private. 

{: #sec-operations}
# Operational Considerations

TBD

# Acknowledgements

TBD
