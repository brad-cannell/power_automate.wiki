Notes on working with Arrays.

# Manually create an array

It can be useful, often for testing, to manually create an array. You can do so in an initialize variable step. For the value, type something like:

```
[
  "BMW",
  "Ford",
  "GMC",
  "Mercedes",
  "GMC",
  "Dodge",
  "BMW"
]
```

Here is a [link to a flow](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/adc8018c-d0d3-49d1-85ae-82b83cbc5526/details) you can use to experiment.

# Select an array element

Use `variables('myArray')[0]` to select the first element of the array named `myArray`.

# Sorting an array

Sorting arrays used to be really difficult and complicated. So far, the method described on [this blog](https://tomriha.com/sort-an-array-with-a-single-power-automate-expression/) seems easy and effective.

  - `sort(variables('myTasksArray'),'createdDateTime')`

# Array properties

* [Documentation for planner task properties](https://learn.microsoft.com/en-us/connectors/planner/)
  * `setProperty(item(),'dueDateTime',variables('daysDueDiff'))`
* [Blog about adding properties](https://technologyblog.rsmus.com/microsoft/power-automate-flows-array-properties)
  * `addProperty(item(),'Company','Test')`