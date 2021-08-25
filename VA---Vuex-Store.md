# VA - Vuex Store

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Benoit Cloutier

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

To keep track of what is happening in the front-end, like keeping track of the conversation, we need to use a state management tool. Luckily, Vue has built a state management tool called [Vuex](https://vuex.vuejs.org/). In addition, we also use this to keep track and modify inbox items.

Essentially, Vuex has four main stages: Actions, Mutations, getters and the state itself. How to use Vuex is very simple. The components dispatches (fancy word for calling) actions. These actions can not change the state and their soul is to commit, (another fancy word for calling), mutations. As you might of guessed it by the name, mutators are the only ones allowed to mutate (modify) the state. Finally, getters are a more efficient way to access the state from anywhere in the application.

For example, on first load of the Virtual Assistant, the home page dispatches an action to populate the chat messages like this: `store.dispatch("emails/initializeMailObject");` This action calls our backend API and receives data to then be committed to a mutator. the mutator receives this data and populates the state with it. Once the state populated, children components of `home.vue` can access the filled stated with getters like so: `store.getters["chatMessages/getChatMessageByIdOrderedByMessagesDate"]`.

See image below for visualisation of the workflow.

![Vuex Store](https://raw.githubusercontent.com/DTS-STN/Virtual-Assistant-Web-App/main/documentation/vuex.png)


One last thing to point out is that a Vue application can have more than one State and each state can be seperated in different files called modules. In Virtual Assistant, they are in 
## Context

Vuex allows the application to use state across all components with simple calls. This has a major long-term benefit and permits for great scalability. In addition, Vuex provides this single source of truth which entails to better readability, testability and maintainability. 

## Goals and Non-Goals 

### Goals 

Our main goal was to set up Vuex prior to starting Virtual Assistant since Vuex require some boilerplate. Once the components could access Vuex, this was deemed successful.

Currently, our main priority is to keep each module and Vuex stages clear and simple.

## Milestones 

What are the high level checkpoints and when do we want to achieve them 

`Start Date: [ some date ]`

```
Milestone 1 - [ goal ] [date]
Milestone 2 - [ goal ] [date]
.
.
.
```

`End Date: [ some date ]`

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


 