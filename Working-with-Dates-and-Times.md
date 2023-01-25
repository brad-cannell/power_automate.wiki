Make better later.

## Sandbox flows

1. [Get date from datetime](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/b3fa3d9c-44bb-4449-904c-a0030ca54cca/details). Add description.

  - `formatDateTime(variables('dateTimeToday'),'yyy-MM-dd')`

2. [Identify tasks created 7 days ago](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/4dfa6a1d-01d8-4d99-a9c1-4c57f9369760/details). 

  - `mod(variables('daysDiffWIP'), 10)`

## Useful functions

Today's date in ticks: `ticks(convertTimeZone(utcNow(), 'UTC', 'Central Standard Time'))`

To convert a stored date variable to ticks: `ticks(item()?['createdDateTime'])`

To convert ticks to days, divide by 864000000000: `div(variables('today'), 864000000000)`

To find the difference between two dates in ticks: `sub(variables('today'),variables('dateCreated'))`

To find the difference between two dates in days: `div(sub(variables('today'),variables('dateCreated')), 864000000000)`

To find out if the number of days is divisible by 7: `mod(variables('daysDiffWIP'), 7)`