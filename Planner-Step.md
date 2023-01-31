# Bucket ids

Sometimes we need the planner ID for the bucket we want to modify. [Here is a link to a simple flow we can use to get bucket IDs](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/eb3bc616-6e24-4646-a2fe-348759548541/details). Here are the existing bucket id's as of 2023-01-31:

* 🤔Maybe/Eventually/Ideas = `V22nFFwtqUSiOJZQWXGYrmQADqc3`
* 🔜NEXT - No Due Date = `_KbUQquhCEqEEQ7bPlEOD2QAGz1F`
* 👨‍💻WIP - No Due Date = `RMg-ppHpJU-KwvzwdcCvImQAP17S`
* 🗓 Tasks With Due Dates = `O2Rm_wi9bkeJvrXh3mtlZ2QAGa3z`
* ♻️Recurring = `IY5nsKORK0CHtJ0QSBwf0GQAATv3`
* 🙋‍♂️ Reminders = `xaoNriRG_UCzT5MHpu3hzGQAAPMn`
* 📩 Email Tasks = `JUqvtrYfH0q55fYEatONp2QAIZLN`
* 📥 Inbox = `bc6ik5s-jE6JPGSt1R5tD2QAOCr7`

# Attachments

## Show on card

When I add an attachment to a task using the `Update task details` step, the Planner task has the `Show on card` property on. This is annoying to me. There doesn't appear to be a straightforward way to change this setting ([for example](https://www.spguides.com/power-automate-create-a-task-in-microsoft-planner/)), so I'm experimenting with workarounds.

  * [This YouTube video](https://www.youtube.com/watch?v=hn9-QERi_cA) shows how to use the `Switch to input entire array` option in the `Update task details step`.

  * [Power Automate community - Show on Card?](https://powerusers.microsoft.com/t5/Building-Flows/Show-on-Card-Microsoft-Planner/td-p/1282978). This post shows how to change the `previewType` property using a `Send an HTTP request` step. I tried it directly and got an error. I may have been that I typed something incorrectly or it may have been that some time needs to pass between creating the task and using an HTTP request to update it. Here is the [documentation for plannertaskdetails](https://learn.microsoft.com/en-us/graph/api/plannertaskdetails-update?view=graph-rest-1.0&tabs=http). I think I need to change the `previewType` property to `"previewType": "noPreview"`.

I'm thinking that I may be able to combine the two resources above to get this done, but I'm running out of time to work on it right now.

* [Blog post on linking to planner tasks](https://powerusers.microsoft.com/t5/Building-Flows/Add-link-to-Planner-Task-in-Eamil/td-p/447771)
  * Because I didn't want to link the planner task to itself, I tweaked the code: `concat('https://tasks.office.com/uthtmc.onmicrosoft.com/Home/Task/',item()?['id'])`