Notes on working with Arrays.

# Sorting an array

Sorting arrays used to be really difficult and complicated. So far, the method described on [this blog](https://tomriha.com/sort-an-array-with-a-single-power-automate-expression/) seems easy and effective.

  - `sort(variables('myTasksArray'),'createdDateTime')`

# Array properties

* [Documentation for planner task properties](https://learn.microsoft.com/en-us/connectors/planner/)
  * `setProperty(item(),'dueDateTime',variables('daysDueDiff'))`
* [Blog about adding properties](https://technologyblog.rsmus.com/microsoft/power-automate-flows-array-properties)
  * `addProperty(item(),'Company','Test')`