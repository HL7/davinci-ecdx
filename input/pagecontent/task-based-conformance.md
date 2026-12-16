{% capture X %}<span style="color:red; font-size:1.5em">&#10008;</span>{% endcapture %}
{% capture OK %}<span style="color:green; font-size:1.5em">&#10004;</span>{% endcapture %}



### Introduction

CDex Task-based transactions have many optional capabilities. Systems may choose some or all of these capabilities and implement any combination. Refer to the CDex [CapabilityStatements] resources for conformance expectations for the various actors and roles. In contrast to the expectations in the CDex CapabilityStatements, Systems should define what they support in their local capability statement in one or more of the following ways:

1. (Preferred) Formally derived implementable profile from [CDex Task Data Request Profile]
2. Document their systems' capabilities for requesting data in `CapabilityStatement.rest.resource.documentation` for the Task resource.

### Actors for [CDex Task Data Request Profile]

- Data Source in the Role of Data Source Server
- Data Consumer in the Role of Data Consumer Client

### Task-based Interaction Functional Requirements

|Capability|Required|Optional|
|:---:|:---:|:---:|
|Signatures||{{OK}}|
|Polling|{{OK}}||
|Subscriptions||{{OK}}|
|Support of Provenance||{{OK}}|
{:.grid}


### Capabilities for Task-based Requests

|Capability|Must Support*|Optional|
|:---:|:---:|:---:|
|Requesting Data Using Codes|{{OK}}||
|Requesting Data Using FHIR RESTful Query Syntax|{{OK}}||
|Requesting Data Using Free Text||{{OK}}|
|Requesting Data Using Questionnaire||{{OK}}|
|Support of Contained Task Outputs||{{OK}}|
|Signatures|{{OK}}||
|Representing The Purpose Of Use (POU) For The Requested Data||{{OK}}|
|Support of Work Queues Tags||{{OK}}|
|Support of Formal Authorizations|{{OK}}||
{:.grid}

\* See the next section

### CDex Must Support Definition

{% include must-support.md %}

{% include link-list.md %}
