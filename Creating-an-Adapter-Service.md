## Introduction

A generic oslc-server can use the oslc-service configured to support some number of OSLC domain resources with default support for resource creation factories, resource preview, selection and creation delegated dialogs, and OSLC query. However there are many instances where we would like to create an adapter that provides existing data sources as OSLC resources. This page provides an overview for how to create such an adapter, describing the steps for designing the adapter, and providing a specific example scenario and adapter for accessing IoT resources through OSLC REST services.

Implementing OSLC capabilities on existing data sources follows a general pattern that involves executing a number of typical design and implementation steps. The following sections describe those steps for an example OSLC adapter - the iot-service. The iot-service is an example of and Express middleware component that provides OSLC access to resources in the [IBM Watson IoT Platform](http://www.ibm.com/internet-of-things/iot-solutions/watson-iot-platform/), and the tools used to develop applications on that platform. 

## 1. Define the Problem

The first step is to define the problem the solution is intended to solve. This can be done by describing use cases and/or specific scenarios that capture the integration capabilities that the OSLC IoT adapter would be intended to solve. For OSLC integration, these use cases are well understood and follow typical patterns for:
* Authentication
* Service discovery
* Resource creation
* Resource preview
* Resource selection and creation delegated dialogs
* Resource query

For our iot-service, our minimal use case is to be able to link from any Rational CLM application (RDNG, Rhapsody/DM, RTC, and/or RQM) to certain elements in the IoT dev or runtime platform. These links are intended to enable broader support of full lifecycle activities including cognitive analytics in order to inform development strategies and priorities. It also provides a means of connecting lifecycle data with physical IoT devices that help realize solution requirements.

For example, the use case could be constrained to be one-way links from RDNG requirements to IoT resources that implement the requirements.

## 2. Decide on an Architecture

There are three typical approaches to providing OSLC capabilities and REST services on existing data sources:
1. **Native Support** - the OSLC capabilities are directly built into the IoT platform and/or dev tools
2. **Plugin** - As a variation of native support, the OSLC capabilities could be built using some extensibility mechanism provided by the IoT platform
3. **Adapter** - a new iot-service can be created using the Adapter Pattern, and used in an iot-server application that is implemented using the native capabilities of the platform.

In the rest of this page we'll assume the adapter approach. This has the advantage that it does not require any changes in the IoT platform or dev tools, and minimizes coupling between applications that use the iot-service and the implementation of the underlying platform resources. 
![iot-service Architecture](https://github.com/OSLC/oslc-service/blob/master/public/images/iot-server-arch.png)

In the case of the iot-server, the oslc-service and ldp-services may only provide some reusable capabilities such as OSLC and LDP header management, entity representations in different content types, generic resource preview and delegated dialogs, etc. It is likely the iot-server will not actually store any resources itself, but will get them all from the IoT platform through the iot-service adapter.

