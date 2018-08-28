# Master agent

Could have different types of master agent depending on the resources available:
* Based on go with MongoDb
* Based on go with local file storage (good for low resources systems like Beaglebone)


# Agents

## With tool
The agent can be run through the command tool similar to docker 
A composer tool can be created to run multiple agents

This agent are stand alone script and can recieve parameters. The idea is that the tool will provide the necesary context to cominucate as a specifi user and any other necesary wraper

## With libraries
Should create libraris to execute an agentfrom any code base. Example:
* Kotlin from android
* Java lib from a server 

# Architecture

## Node
A node acts as a comunicator between the agents.
The node is the only one that defines comunication url with other nodes.
The node will brodcast to the nodes only if the node is subscribed to that namespace.

## Agent
Should have a simple execution with:
* type of interaction (storage, not sure what type oef)
* Subscribe to update
* Brodcast update

Should contain only simple actions

## Update

Should have:
* namespace. Example: "userInterface.in.keyboard"
* priority: Number: 50
* object: Will be the updated status

Need to define the updates that are streaming


# Life cicle

1. Action
     subscribe to a node
  Result
      Will respond with the current status of that namespace
2. 
# TODO
* Need to define the communication protocol (gRPC? with a defined methods)


