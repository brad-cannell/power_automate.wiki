# Overview

Notes on using Power Automate

# TOC

* [Link](#link)

# Creating text

Trying to create text that will go in the notes section of a planner task.

# Dates

Make better later.

## Sandbox flows

1. [Get date from datetime](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/b3fa3d9c-44bb-4449-904c-a0030ca54cca/details). Add description.

  - `formatDateTime(variables('dateTimeToday'),'yyy-MM-dd')`

Today's date in ticks: `ticks(convertTimeZone(utcNow(), 'UTC', 'Central Standard Time'))`

# HTML Tables

## Scenario 1

I have a [flow that creates a planner task when I flag it](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/d5d6a613-0c88-4ed5-9b78-7dce4dd30b82/details). I want to create an HTML table that contains information about that email (e.g., date sent, sender and subject) that I can insert into the notes section of the planner task card. 

## Sandbox flows

1. [Create an HTML table from an email](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/new?trigger=providers%2FMicrosoft.ProcessSimple%2FoperationGroups%2FFlow%2Foperations%2FFlowButton)