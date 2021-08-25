# Major Components Overview

![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Tisham Islam

Reviewers: Benoit Cloutier,

## Overview  

This is a brief description and overview of what the major components of this project are and how they behave, explanations for the file structure, etc. This is aimed towards people who are not familiar with this application, but are familiar with web development. This doc's main portions will be separated into two pieces: File Structure and Components. 
The main components of our application are as follows: 
* ConversationWindow
* MessageList
* MessagesContainer
* Inbox

## Context

Components are essential for developing large applications as it allows for the app to be split into smaller parts that can be reused and maintained individually. Understanding how these components work together is necessary to understand and develop the greater application.

## Goals and Non-Goals 

### Goals 

* describe what the major components do and how they relate to each other
* describe how the component file structure is organized
* overall, give new contributors enough information to get started with the project

### Non-Goals 

* give lots of minute details
* explain what components are

## Testability, Monitoring and Alerting 

This is tested using Jest, vue-test-utils and Cypress. We use Github actions to make sure that each PR passes these tests so that they don't break the app if they're merged and if we didn't notice the mistake when we approve the PR. 

## File Structure

### Components
We use an "atomic" file structure within this project, where bigger and more complex components that include child components get separated from the simpler/smaller components as follows: 
* Atoms are generally comprised of a handful of native HTML components and maybe have basic JS logic
* Molecules generally have some atoms in them and have some more advanced JS logic attached
* Organisms will make up most of the content, handle lots of JS logic, and have both molecules and atoms as children

### Tests
Jest unit tests for components are in the \_\_tests\_\_ folder, and are organized in a structure mirroring that of the src directory that is tested e.g. \_\_tests\_\_/components/atoms holds tests for the components in the src/components/atoms directory. We are also using [vue-test-utils](https://next.vue-test-utils.vuejs.org/guide/) for the unit tests.  
Cypress end-to-end tests are located in the cypress/integration directory. We have only added basic tests so far, so they do not have a more elaborate folder structure.

### i18n
Translation keys are located in src/locales.

### Vuex
The src/store directory holds all the Vuex store information. These are subdivided into modules that relate to their respective components (e.g. emails module relates to MessageList component). Refer to our [VA Vuex Store](https://github.com/DTS-STN/Virtual-Assistant-Web-App/wiki/VA---Vuex-Store) documentation for more information.

## Major Components

### Inbox
This component contains a number of InboxItems that, when clicked, leads to content that is viewed within the MessagesContainer (see below). Each InboxItem displays the name of the sender, a preview of the latest message and a blue dot to indicate a message is unread or the date the last message was sent if the message is read. This preview is generated via the inbox store module getting some info from the other stores. The Inbox also knows whether the sender's messages are a conversation or if they're a set of emails.
This component makes use of the inbox store module.

### MessagesContainer
This component contains either the ConversationWindow, the MessageList, or the ConversationLoading components, based on what InboxItem is selected and if the application is still loading. It also contains the Inbox component. This acts as a wrapper for the main content, to avoid code repetition, to handle logic between the Inbox and ConversationWindow/MessageList, and to ensure that the structure of the main content is maintained. To use an analogy, this is the "skeleton" that maintains the form of the "meat" of the application.

### ConversationWindow
This component holds the conversation with the VA chatbot (and maybe other conversations in the future). It generates a list of ChatMessages that can be navigated via the keyboard by pressing the "enter" key. It also has a TextInput that holds some ChatOptionButtons for quick replies, and pressing the up arrow key while on the input box lets you navigate messages.
This component makes use of the chatMessages store module.

### MessageList
This component holds a list of messages sent from a certain entity (only Job Bank at the moment). 
This component makes use of the emails store module.

## Additional Notes

### Magic Numbers 
The site changes to the desktop view at **640** px viewport width. This number is used in some places when checking if the site is in mobile or desktop view.

### CSS/Styling
For the most part, we try to focus 100% on styling with [Tailwind](https://tailwindcss.com/). In cases where this isn't possible, we use scoped style tags in our components, like so:
```Vue
<style scoped>
#conversationWindow > :first-child {
  margin-top: auto !important;
}
</style>
```


## Open Questions 

None at the moment, I think.