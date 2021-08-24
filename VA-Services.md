# [ Title of Design Doc ]

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
![archived](https://img.shields.io/badge/Status-Archived-lightgrey)

Authors: Benoit Clouter

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

In order to get information from an external source, the Virtual Assistant needs a way to demand it somewhere else. This code is located in our `services` folder because it acts as a service.

As of now, there are two services needed:
1. The chat-bot itself and;
2. The emails received (Job Banks as a placeholder for now)

For now, the emails are generated from a fake endpoint in our `public/data/(en|fr)/emails`. As for the bot, it is using an external source with DirectLine.js.


## Context

The Virtual Assistant is here to act as a "front door" for the service provided. In other words, the front-end should be decoupled from the back-end. So, no matter how the back-end changes, it should not affect the front-end. For this reason, the back-end is in a completely different location. As such, we need a way to call the back end to create a connection to then exchange messages with the bot.

The same will apply to a future email service.

## Goals and Non-Goals 

### Goals 

* This `services` folder has one and only one job: listen to the requests coming from the Vuex store and send back the data or an error.
* Success is be deemed when the services connects with the external source, and provides the requested data.

### Non-Goals 

* This has no value for the looks of the front-end. It also does not handle errors. In other words, if there is an error with the connection, it should simply send the error back to the Vuex and let the front-end handle it how ever it must.


## Milestones 

What are the high level checkpoints and when do we want to achieve them 

`Start Date: July 24th, 2021`

```
Milestone 1 - First Successful Connection (console logs) July 24th, 2021
Milestone 2 - Connecting Vuex and Services July 25th, 2021
Milestone 3 - On front-end initial load, call the Services [July 26th, 2021]
.
.
```

`End Date: N/A`

## Existing Solution 

If there is an existing solution what is it, why does it need to be changed ( maybe illustrate problems through a diagram ) ... link to the old design doc if necessary 

## Proposed Solution 

Technical Architecture section... describe in technical details the new solution and how it will solve the outline problems. Be detailed here... diagrams are always an asset. A developer should be able to read this section and understand what they need to do while you not being there

## Testability, Monitoring and Alerting 

How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed


 