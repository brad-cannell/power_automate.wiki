# Overview

This page contains details for production flows.

## TOC

* [Active flows](#active-flows)
  * [Slow email response times](#slow-email-response-times)
  * [Flagged email to planner task](#flagged-email-to-planner-task)
  * [Daily email with incomplete planner tasks](#daily-email-with-incomplete-planner-tasks)
* [Inactive flows](#inactive-flows)

# Active flows

## Slow email response times

[Recurring Automatic Outlook Reply - Slower email response times than I would like](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/242e6949-a800-401b-b9a8-a4e9fc058e4e/details). Each morning, this flow creates an automatic reply in Office 365 Outlook. It tells senders that my email response times are currently slower than I would like, gives them the names of others they can contact, and tells them how to contact me for urgent matters.

## Flagged email to planner task

[Create Planner Task From Email - To-do Trigger](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/d5d6a613-0c88-4ed5-9b78-7dce4dd30b82/details). When I flag an email in outlook, this flow will create a planner task. The title of the task will be set to the subject line of the email and the email will be linked as an attachment.

### Development notes

A previous version of this flow (prior to setting up this repo/wiki) didn't add a link to the email in the notes section of the planner task. Instead, it copied the body of the email to the notes section of the planner task and added any email attachments as attachments in the planner task. The current version of the flow has the following advantages:
* Attachments aren't transferred when a task is moved or copied, but the link to the email is.
* Takes up less storage. You don't have to save all of those attachment files anywhere.

In a previous version of this flow (prior to setting up this repo/wiki), the flow would automatically remove the flag from the email after creating the planner task. I decided that I wanted to try out having the email remain flagged after the task is created. That should make it easier for me to find the email in my inbox later if I need to -- particularly if I change the name of the task so that it doesn't match the subject line of the email anymore. All I did to make this change was to delete the `Delete to-do (V2)` action. See below.

<img width="629" alt="Screenshot 2023-01-23 at 5 22 29 PM" src="https://user-images.githubusercontent.com/12264987/214174812-017e1f21-f9fa-4e93-a575-0cd3d3daf2ec.png">


## Daily email with incomplete planner tasks

[Send a daily email of incomplete Planner tasks with no due date](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/40ee45b0-edd5-4ee7-a12a-d44d51f6fe99/details). On a daily basis, receive an email with incomplete Planner tasks in HTML table format. Includes tasks from the WIP and Next buckets only.

### Development notes

I think I'd like to deprecate this flow in favor of creating a new flow that will create reminder "tasks" in planner instead.
* Emails are easy to overlook, ignore, or delete without even opening.
* Can I have Power Automate create a task reminder every X number of days from the task creation time.
* This would also allow me to use tasks with due dates for actual due dates.

# Inactive flows


