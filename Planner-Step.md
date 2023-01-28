# Bucket ids

Sometimes we need the planner ID for the bucket we want to modify. [Here is a link to a simple flow we can use to get bucket IDs](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/eb3bc616-6e24-4646-a2fe-348759548541/details).

# Other

* [Blog post on linking to planner tasks](https://powerusers.microsoft.com/t5/Building-Flows/Add-link-to-Planner-Task-in-Eamil/td-p/447771)
  * Because I didn't want to link the planner task to itself, I tweaked the code: `concat('https://tasks.office.com/uthtmc.onmicrosoft.com/Home/Task/',item()?['id'])`