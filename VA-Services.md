# Virtual Assistant Services

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Benoit Cloutier

Reviewers: Tisham Islam started reviewing this on 2021/08/25

## Overview  

In order to get information from an external source, the Virtual Assistant needs a way to access it somewhere in our code. This can be done through a "service" that sends/receives information to/from the external source. These services are located in our `src/services` directory.

As of now, there are two services needed:
1. The chat-bot itself, in the `chatMessages.js` service file and;
2. The emails received (Job Banks as a placeholder for now), in the `emails.js` service file 

For now, the emails are generated from a fake endpoint in our `public/data/(en|fr)/emails`. As for the bot, it is using an external source with DirectLine.js.


## Context

The Virtual Assistant is here to act as a "front door" for the service provided. In other words, the front-end should be decoupled from the back-end. So, no matter how the back-end changes, it should not affect the front-end. For this reason, the back-end is in a completely different location. As such, we need a way to call the back-end to create a connection to then exchange messages with the bot.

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
Milestone 1 - First Successful Connection (console logs) [July 24th, 2021]
Milestone 2 - Connecting Vuex and Services [July 25th, 2021]
Milestone 3 - On front-end initial load, call the Services [July 26th, 2021]
```

`End Date: N/A`

## Existing Solution 

![VA-services](https://raw.githubusercontent.com/DTS-STN/Virtual-Assistant-Web-App/main/documentation/VA-Services.svg)

## Testability, Monitoring and Alerting 

All tests for the services are handled in our Vuex stores (`__tests__/store/modules`). The reason is that the services will only send back data or an error — there are no other possibilities. Depending on what the Vuex store receives, it will generate data in a way that the front-end does not crash. As such, the services don't need to be tested directly. 

## Additional Impacts
 
examples:
* To connect to an external source, in the case of the chat-bot, we are using secret keys. This needs to be secured in an `.env` file.
* Anything else?


## Open Questions 

More of a statement: please edit this file as you see fit. 


 