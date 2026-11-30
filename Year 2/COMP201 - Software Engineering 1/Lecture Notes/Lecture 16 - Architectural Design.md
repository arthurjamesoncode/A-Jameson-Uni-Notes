## Architectural Design
Architectural Design is the process of establishing the overall structure of a software system. The output of this process is called the **system architecture**.

There is some terminology that we need to go over before we can start to talk about these systems:
- A **sub-system** is just part of a system. Generally would have a certain set of responsibilities (for example card payments).
- A **service** is a standalone component that provides user functionality
- In **C4** notation, a container is an application or datastore. This could be sub-system or service
- A **microservice** is a service which is focused on a **single, well-defined** task. Build testing and development of this can/should be done in isolation and it can have it's own database.

Architectural design should be done early in the system design process. This stage represents the link between the specification and the design processes.

Usually architectural design would be done in parallel with some parts of specification. It involves identifying major system components and their communications. 

The main three steps of architectural design are:
- **System structuring** - The system is decomposed into several principal sub-systems and communications between these sub-systems are identified.
- **Control modelling** - A model of the control relationships between the different sub-systems is established
- **Modular decomposition** - The identified sub systems are decomposed into modules
## Microservice
A microservice provides a single focused function, and can be integrated with other microservices to provide a whole application level service. 

Each microservice has it's own database/datastore and should be loosely coupled from the rest of the application. This means that each microservice could be developed, tested, and deployed separately by different teams.

Similarly each microservice can be stopped/started and re-deployed independently of other microservices. 

Often they will be connected using HTTP, and information will be transferred between them using JSON or XML.

Sub-systems, and the microservices which make them up can both be modelled as C4 containers. For example see the security system container diagram below
![[security_service.png]]

All external requests are handled via an API interfaced, which should be well defined.
## System Structuring
System structuring is the process of decomposing the system into interacting sub-systems. The design is usually presented as a block structure presenting an overview of the system structure. There may also be more specifics models that show how sub systems interact or are distributed.

![[packing_robot_control.png]]

A sub-system is a system which makes up part of a greater system. The operation of a sub-system is independent of the services provided by other sub-systems.

In contrast, a module is a system component that provides services to other components but isn't considered a full system.

Some examples of sub-systems are:
- Database access layers
- Authentication services
- Payment services
- Email services
- etc.

Modelling with sub-systems is an added layer of abstraction which allows you to design the architecture of the full system. Well defined sub-systems should be very loosely coupled from each other.

A number of different architectural models may be produced during the design process. Each model presents different perspectives on the architecture:
- **Static structural models** show the major systems components
- **Dynamic process models** show the process structure of the system
- **Interface models** define sub-system interfaces
- **Relationships models** show the interactions between interfaces (e.g. data flow diagrams)

## Repository Model & Client Server
Sub-systems must exchange data. This can be done in two ways:
- Shared data is held in a central database/repository and may be accessed by all sub-systems
- Each sub-system maintains its own database and passes data explicitly to other sub-systems

The second approach is the one used by microservices architecture.

The repository model is most commonly used if there is a large amount of data to be shared.

It is possible to use both of these at the same time. 

**Client-Server architecture** is a distributed system model which shows how data a processing is distributed across a range of components:
- Stand alone servers which provide services
- Clients which use these services
- A network which allows clients to access the servers

![[client-server-model.png]]

Below you can see an example of this architecture.

>I think it's worth specifying that there are usually many more clients than there are servers, since that is not clear from the above image. 

Advantages:
- Straightforward distribution of data
- Makes effective use of networked systems
- Easy to expand/upgrade servers
Disadvantages:
- No shared data model, so subsystems may use different data organisation making data interchange inefficient
- Redundant management in each server
- No central register of names and services, making it hard to find out what names and services are currently available
## Control Models
Control models are concerned with the control flow between sub-systems. There are two main ways to do this:
- Centralised control - One sub-system has overall responsibility for control and starts and stops other sub-systems
- Event-based control - Each sub-system can respond to externally generated events from other sub-systems or the system's environment
### Centralised Control
In centralised control, there are two main types of model depending on if there are sequential or parallel/concurrent systems.

The **call-return model** is a top-down subroutine model where control starts at the top of a subroutine hierarchy and moves downwards (sequential systems).
![[call-return.png]]

The **manager model** is where one system acts as the manager, and controls the stopping, starting and coordination of other system processes (parallel/concurrent systems). You could apply such a model in a microservices architecture.

![[manager-model.png]]
### Event Based Control
Event driven models are driven by externally generated events. The timing of these events is out of the control of the sub-systems which process the event.

There are two event driven models:
- Broadcast models - An event is broadcast to all sub-systems and any sub-system which can handle the event may do so
- Interrupt-driven models - Used in real-time systems where interrupts are detected by an interrupt handler and passed to some other component for processing

The **broadcast model** is effective in integrated sub-systems/microservices on different computers in a network. 

Sub-systems register an interest in specific events. When these occur, control is transferred to the sub-system which can handle the event.

The control policy is not embedded in the event and message handler, the sub-systems decide what happens for events that are of interest to them. The only thing the sub-systems doesn't know is when the event will happen. 

For example if there are 10 instances of a login microservice on the network and a login request is sent by a client, then all the registered services will see this. 
- The first one to reply sends confirmation to the login
- If one of the instances is delayed or failed the service is unaffected
- The replies can be staggered randomly allowing the others to see replies (to prevent duplicate responses)

**Interrupt-driven models** are used in real-time systems where fast responses to an event are essential. 

There are a list of known interrupt types and a handler is defined for each type. Each type is associated with the memory location of the handler and a hardware switch causes transfer to its handler. 

This allows very fast responses but is complex to program and difficult to validate.

>This was seen in [[Lecture 8 - Operating Systems, Multitasking, & Processes]] and it's successive lectures since this is used in operating systems.

![[Screenshot 2026-11-30 155452.png]]

## Modular Decomposition
Modular decomposition is a lower level process than system structuring and involves decomposition sub-systems into modules.

The two models for modular composition covered are:
- Object model - The system is decomposed into interacting objects
- Data-flow model - The system is decomposed into functional modules which transform inputs to outputs (also called the pipeline model)

If possible, decisions about concurrency should be delayed until modules are implemented.

We have seen both of these before and will cover these in further detail throughout the course. 

Object-Oriented decomposition is concerned with identifying:
- Object classes
- Their attributes
- Operations

When implemented, instances of objected would be created from these classes and some control model would be used to coordinate object operations.

