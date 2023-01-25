We have used this action to filter my list of planner tasks.

We've needed to use `Advanced Mode` for some filtering operations. Here are some examples:

* To filter for tasks that are not complete: `@not(equals(item()?['percentComplete'], int(100)))`
* To filter for tasks in a specific bucket: `@equals(item()?['bucketId'], '_KbUQquhCEqEEQ7bPlEOD2QAGz1F')`
  * [We can use this simple SB flow to get bucket ids](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/eb3bc616-6e24-4646-a2fe-348759548541/details)
* To combine both filters: `@and(not(equals(item()?['percentComplete'], int(100))),equals(item()?['bucketId'], '_KbUQquhCEqEEQ7bPlEOD2QAGz1F'))`