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

## TODO
* Need to define the communication protocol (gRPC? with a defined methods)


