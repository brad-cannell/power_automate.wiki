This page contains information about my production Planner flows that primarily modify the behavior or Microsoft Planner or have a primary goal of making it easier to effectively/efficiently manage Planner tasks.


# TOC

* [Active flows](#active-flows)
  * [Create reminder cards in Planner for Next tasks](#create-reminder-cards-in-planner-for-next-tasks).
  * [Create reminder cards in planner for tasks with due dates](#create-reminder-cards-in-planner-for-tasks-with-due-dates)
  * [Create reminder cards in Planner for WIP tasks](#create-reminder-cards-in-planner-for-wip-tasks). Coming soon.
  * [Flagged email to planner task](#flagged-email-to-planner-task)
* [Inactive flows](#inactive-flows)
  * [Daily email with incomplete planner tasks](#daily-email-with-incomplete-planner-tasks)


# Active Flows

Active flows are production flows that are currently running (i.e., not turned off).

## Create reminder cards in Planner for Next tasks

[Create reminder cards in Planner for Next tasks](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/379b1358-83ba-434a-938a-fded3bc525f0/details). Each morning at 1:00 AM, this flow calculates the number of days since creation for each Planner task in `SPH Cannell Private/Cannell Tasks/🔜NEXT - NO DUE DATE`. It creates a reminder task in `SPH Cannell Private/Cannell Tasks/📥 Inbox` if the difference between the day it was created and today is a multiple of 7.

## Create reminder cards in Planner for WIP tasks

Coming soon.

## Create reminder cards in Planner for tasks with due dates

[Create reminder cards in planner for tasks with due dates](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/d44143e4-7400-43ed-a29f-a67650f3d4b1/details). Each morning at 1:00 AM, this flow calculates the number of days until due and the number of days since creation for each Planner task in `SPH Cannell Private/Cannell Tasks/🗓 Tasks With Due Dates`. It creates a reminder task in `SPH Cannell Private/Cannell Tasks/📥 Inbox` if the task is due tomorrow, due in 3 days, or the difference between the day it was created and today is a multiple of 7.

### Relationships

This task is closely related to:

* [Create reminder cards in Planner for Next tasks](#create-reminder-cards-in-planner-for-next-tasks)
* [Create reminder cards in Planner for WIP tasks](). Coming soon.

This task wholly or partially replaces:

1. [Daily email with incomplete planner tasks](#daily-email-with-incomplete-planner-tasks)

## Flagged email to planner task

[Create Planner Task From Email - To-do Trigger](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/d5d6a613-0c88-4ed5-9b78-7dce4dd30b82/details). When I flag an email in outlook, this flow will create a planner task. The title of the task will be set to the subject line of the email and the email will be linked as an attachment.

### Development notes

A previous version of this flow (prior to setting up this repo/wiki) didn't add a link to the email in the notes section of the planner task. Instead, it copied the body of the email to the notes section of the planner task and added any email attachments as attachments in the planner task. The current version of the flow has the following advantages:
* Attachments aren't transferred when a task is moved or copied, but the link to the email is.
* Takes up less storage. You don't have to save all of those attachment files anywhere.

In a previous version of this flow (prior to setting up this repo/wiki), the flow would automatically remove the flag from the email after creating the planner task. I decided that I wanted to try out having the email remain flagged after the task is created. That should make it easier for me to find the email in my inbox later if I need to -- particularly if I change the name of the task so that it doesn't match the subject line of the email anymore. All I did to make this change was to delete the `Delete to-do (V2)` action. See below.

<img width="629" alt="Screenshot 2023-01-23 at 5 22 29 PM" src="https://user-images.githubusercontent.com/12264987/214174812-017e1f21-f9fa-4e93-a575-0cd3d3daf2ec.png">


# Inactive Flows

Inactive flows are production flows that are not currently running (i.e., turned off).

## Daily email with incomplete planner tasks

[Send a daily email of incomplete Planner tasks with no due date](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/40ee45b0-edd5-4ee7-a12a-d44d51f6fe99/details). On a daily basis, receive an email with incomplete Planner tasks in HTML table format. Includes tasks from the WIP and Next buckets only.

### Development notes

I think I'd like to deprecate this flow in favor of creating a new flow that will create reminder "tasks" in Planner instead.
* Emails are easy to overlook, ignore, or delete without even opening.
* Can I have Power Automate create a task reminder every X number of days from the task creation time?
* This would also allow me to use tasks with due dates for actual due dates.

### Replaced by 

* [Flagged email to planner task](#flagged-email-to-planner-task)
* [Create reminder cards in Planner for Next tasks](#create-reminder-cards-in-planner-for-next-tasks)
* [Create reminder cards in planner for tasks with due dates](#create-reminder-cards-in-planner-for-tasks-with-due-dates)
* [Create reminder cards in Planner for WIP tasks](#create-reminder-cards-in-planner-for-wip-tasks). Coming soon.
