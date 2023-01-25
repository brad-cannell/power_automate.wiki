Make better later.

## Sandbox flows

1. [Get date from datetime](https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/b3fa3d9c-44bb-4449-904c-a0030ca54cca/details). Add description.

  - `formatDateTime(variables('dateTimeToday'),'yyy-MM-dd')`

Today's date in ticks: `ticks(convertTimeZone(utcNow(), 'UTC', 'Central Standard Time'))`

To convert a stored date variable to ticks: `ticks(item()?['createdDateTime'])`