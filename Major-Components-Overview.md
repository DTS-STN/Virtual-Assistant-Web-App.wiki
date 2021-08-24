# Major Components Overview

![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Tisham Islam

Reviewers: TBD [Name of who reviewed this Design Doc and when]

## Overview  

This is a brief description and overview of what the major components of this project are and how they behave, explanations for the file structure, etc. This is aimed towards people who are not familiar with this application. This doc's main portions will be separated into two pieces: File Structure and Components.

## Goals and Non-Goals 

### Goals 

* describe what the major components do and how they relate to each other
* describe how the component file structure is organized
* most importantly, give new contributors enough information to get started with the project

### Non-Goals 

* give lots of minute details for how this project is built

## File Structure

### Components
We use an "atomic" file structure within this project, where bigger and more complex components that include child components get separated from the simpler/smaller components. Atoms are generally comprised of a handful of native HTML components, maybe some JS, and are on the smaller side. Molecules generally have some atoms in them and have some JS logic attached, while Organisms will make up most of the content and handle lots of JS logic. These components are organised accordingly.

### Tests
Jest unit tests for components are in the \_\_tests\_\_ folder, and are organized in an atomic structure mirroring that of the actual components. We are also using [vue-test-utils](https://next.vue-test-utils.vuejs.org/guide/) for the unit tests.
Cypress end-t0-end tests are located in the cypress/integration folder. We have only added basic tests so far, so they do not have any more specific folders.

## Major Components

### MessagesContainer

### Conversation Window

### MessageList