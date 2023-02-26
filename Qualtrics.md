# TOC

* [Useful Links](#useful-links)
* [Create a Qualtrics API token](#create-a-qualtrics-api-token)
* [API Basics](#api-basics)
* [Getting Qualtrics data into Power Automate](#getting-qualtrics-data-into-power-automate)
* [Send a survey from Power Automate](#send-a-survey-from-power-automate)

# Useful Links

* [Qualtrics API documentation](https://api.qualtrics.com/6b00592b9c013-start-response-export)
* [Blog post](https://wxwr.medium.com/syncing-qualtrics-survey-results-to-excel-and-powerbi-using-power-automate-f0cafebeb466)

# Create a Qualtrics API token

We will need our API token to get and send requests to the Qualtrics API. [More on this topic here](https://www.qualtrics.com/support/integrations/api-integration/overview/#GeneratingAnAPIToken)

* Log into Qualtrics.

* Click on my profile icon in the upper-right corner.

* Click `Account Settings`.

* Click the `Qualtrics IDs` tab.

* There is an `API` box. We may already have a token there, or we can click `Generate Token`.

# API Basics

The current Qualtrics API system uses a root URL to perform requests. The root URL is the foundation for any API request. Notice that the protocol is https and thus is encrypted to ensure the protection of your credentials. 

The root URL for the UTHealth account is: `https://uthtmc.az1.qualtrics.com/API/`

## Passing parameters

Parameters are the building blocks for your requests. Each API request requires several global parameters to be passed to Qualtrics, as well as more request-specific parameters and a few optional ones. [More on this topic here](https://www.qualtrics.com/support/integrations/api-integration/overview/#GettingStarted)

## Getting survey IDs

* Log into Qualtrics.

* Click on my profile icon in the upper-right corner.

* Click `Account Settings`.

* Click the `Qualtrics IDs` tab.

* There is a `Surveys` box. Each of the survey IDs are listed there.

For example, the survey ID for the `Test Weekly Check-in` survey is `SV_0TVWcRTrN3EmOlE`

The root URL combined with the survey ID is: `https://uthtmc.az1.qualtrics.com/API/v3/surveys/SV_0TVWcRTrN3EmOlE`

# Getting Qualtrics data into Power Automate

[This blog post was really helpful](https://wxwr.medium.com/syncing-qualtrics-survey-results-to-excel-and-powerbi-using-power-automate-f0cafebeb466)

Currently, there is no Qualtrics data source available in PowerBI or Power Automate. In the meantime, we can use Power Automate and Excel (or SharePoint Lists) to get our Qualtrics survey data.

Steps:

* [Create a Qualtrics workflow](#create-a-qualtrics-workflow)
* [Create a table to hold the responses](#create-a-table-to-hold-the-responses)
* [Create a Power Automate flow](#create-a-power-automate-flow)
* [Finish the Qualtrics workflow](#finish-the-qualtrics-workflow)
* [Connect the Power Automate flow to data storage](#connect-the-power-automate-flow-to-data-storage)
* [Test the flow](#test-the-flow)

## Create a Qualtrics workflow

* Navigate to the survey we want to export responses from. For example, [Test Weekly Check-in](https://uthtmc.az1.qualtrics.com/survey-builder/SV_0TVWcRTrN3EmOlE/edit)

* Click the `Workflows` tab.

* Click `+ Create a workflow`.

* Choose `Started when an event is received`.

* Choose `Survey response`.

* Choose `Newly created responses` and `Finish`.

* Click the `+` button in the `Workflow editor` tab that opens next.

* Choose `Add a task`.

* Choose `WebService`.

* Choose `Non-authenticated web service`.

* Change the `Request` dropdown from `GET` to `POST`. We will add the `URL` later. We need to grab it from the `When an HTTP request is received` step we will create later in our Power Automate flow.

* Jump down to the `Body` section of the `WebService` window. We will create a JSON object in this section composed of key-value pairs. 
  * The key will be the name we want to assign to the question value in the JSON object. For example, `Q1` or `How are you doing?`.
    * It isn't clear why, but it seems like there are fewer problems when we explicitly type in the key values than we pipe in question text as the key value.
  * The value will be the Qualtrics programming syntax that tells Qualtrics to insert the response given to the survey question of our choosing. For example, `${q://QID2/ChoiceGroup/SelectedChoices}`. However, we don't really need to learn to use the Qualtrics syntax if we don't want to. Instead, we can use the `{a}` button to select the value we want.
  * Select the data type. If we are unsure, we can always select `String`. 

## Create a table to hold the responses

[This blog post uses an Excel workbook](https://wxwr.medium.com/syncing-qualtrics-survey-results-to-excel-and-powerbi-using-power-automate-f0cafebeb466). Here, we will also create a SharePoint List so that we can evaluate the pros and cons of both options.

### Excel Table

* Navigate to OneDrive or a SharePoint document library. Here, we are using the [SPH Cannell Private document library](https://uthtmc.sharepoint.com/sites/SPHCannellPrivate/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FSPHCannellPrivate%2FShared%20Documents%2FGeneral&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).

* Create a new Excel file. 

* Name the file. For this example, we will name it [Test Weekly Check-in.xlsx](https://uthtmc.sharepoint.com/:x:/r/sites/SPHCannellPrivate/_layouts/15/Doc.aspx?sourcedoc=%7Ba826964c-88e2-48eb-8840-0cb2803eef49%7D&action=editnew).

* Add a column to contain each survey question-response. Note that some questions -- for example, form questions -- can produce more than one response.

* Create a table in the Excel file.
  * Highlight the columns we just created and click `Home` > `Format As Table`. 
  * Select a theme (can be changed later). 
  * Check `My table has headers` on.
  * Click `OK`.

* Name the table (optional, but useful)
  * Click in the `Name box` immediately to the left of the formula bar. 
  * Click the table name in the dropdown list. By default, it will likely be called `Table1`.
  * Click the `Table Design` tab.
  * Change the table name in the `Properties` section. Here, we will name it `TestWeeklyCheckIn`.

### SharePoint list

* Navigate to [Lists](https://uthtmc-my.sharepoint.com/personal/michael_b_cannell_uth_tmc_edu/_layouts/15/Lists.aspx).

* Click `+ New list`.

* Choose `+ Blank list` -- or one of the other options if that makes more sense. 

* Name the list, etc. For this example, we will name the list `Test Weekly Check-in`. Select a location to save the list to. For this example, we will use `SPH Cannell Private`. Click `Create`. [Link to test list](https://uthtmc.sharepoint.com/sites/SPHCannellPrivate/Lists/Test%20Weekly%20Checkin/AllItems.aspx?env=WebViewList&origin=createList&viewid=3b039ed8%2Dffad%2D4816%2D8200%2D695da0c5e19b)

* Add a column to contain each survey question-response. Note that some questions -- for example, form questions -- can produce more than one response. 

## Create a Power Automate flow

* Start the flow with a `When an HTTP request is received` step.

* Click `Use sample payload to generate schema`. Enter a key-value pair for each key-value pair we entered in the `Body` section of the `WebService` window. The value can be made up. Its purpose is just to tell Power Automate what kind of data to expect (i.e., string, number, etc.) All of the pairs should be wrapped in curly braces. For example, `{"name": "Brad", "age": 41}`.

For our test data (Just type this out manually based on questions and responses in survey):
```
{
  "Date": "string",
  "How are you doing": 5,
  "What are you working on this week": "string",
  "Goal 1": "string",
  "Goal 2": "string",
  "Goal 3": "string",
  "Challenge 1": "string",
  "Challenge 2": "string",
  "Challenge 3": "string",
  "Percentage": "string",
  "Have Support": "string",
  "What Support": "string"
}
```

* Click `Done`.

* Add a `Compose` step and add the `Body` of the `When a HTTP request is received` step to the `Inputs` field. Name the step appropriately. For example, `Compose - Date check: Returned JSON body`.

* Click `Save`.

* Open the `When a HTTP request is received` step and there should now be a URL in the `HTTP POST URL` box. Copy that URL.

## Finish the Qualtrics workflow

* Return to the Qualtrics workflow.

* Paste the URL we copied from the `When a HTTP request is received` step in our Power Automate flow into the `URL` field of the `Request` section of the `WebService` window. 

* Click `Save`.

## Connect the Power Automate flow to data storage

For this test, we are adding our responses to and Excel table (created above) _and_ and SharePoint List (created above). We need to add a step to our Power Automate flow that will pass the survey values to each of our data repositories.

* Add to Excel
  * Create a new `Add a row into a table` (Excel Online) step. Name the step appropriately. For example, `Add a row into a table - Latest survey response`.
  * Select a `Location`. In this example, `Group - SPH Cannell Private`.
  * Select the `Document Library`. In this example, `Documents`.
  * Select a `File`. In this example, `/General/Test Weekly Check-in.xlsx`.
  * Select a `Table`. In this example, `TestWeeklyCheckIn`.
  * Pass a value from the `Dynamic content` list to each column of the table. For example, `How are you doing` (from HTTP request step) to `How are you doing`.
  * Click `Save`.

* Add to the SharePoint List
  * Create a new `Create item` step. Name the step appropriately. For example, `Add a row into a table - Latest survey response`.
  * Select a `Site Address`. In this example, `SPH Cannell Private`.
  * Select the `List Name`. In this example, `Test Weekly Check-in`.
  * Pass a value to the `Title` column. In this example, we are passing the text string `Test`. In production, we might want to use the survey respondent's name or email address. 
  * Pass a value from the `Dynamic content` list to each column of the list. For example, `How are you doing` (from HTTP request step) to `How are you doing`.
  * Click `Save`.

## Test the flow

* In Power Automate
  * Click `Test` > `Manually` > `Test`.

* In Qualtrics
  * Navigate to the survey's Preview mode and fill out the survey.

## Gotchas

Here are some things to look out for.

* Check the Qualtrics workflows run history to see if the workflow ran successfully or not.

* Make sure the URL in the `When a HTTP request is received` step and the Qualtrics workflow match.

* Make sure the JSON schema in the `When a HTTP request is received` step matches what is being sent over by the Qualtrics workflow.

* Double check the columns names and values in
  * The Qualtrics workflow.
  * The Excel table or SharePoint list.
  * The Power Automate steps that add a row to the Excel table or SharePoint list.

Link to `Test Weekly Check-in` for API:
`https://uthtmc.az1.qualtrics.com/API/v3/surveys/SV_0TVWcRTrN3EmOlE/export-responses`

# Send a survey from Power Automate

Why would we want to use Qualtrics when we already have Microsoft Forms? Because Qualtrics has so many more capabilities than Forms. If we can use the API to interact with Qualtrics from Power Automate just as easily as we can interact with Forms, then it seems like the best option.

One potential downside to using Qualtrics is the difficulty in getting survey respondent metadata (e.g., name, email) that we can save alongside the survey responses. If we use a Qualtrics survey link inside of an email sent from Power Automate, the response is anonymous.

Here, we explore having Power Automate tell Qualtrics to send a survey out using an API call. 

Steps: 

* Create a survey in Qualtrics.
* [Create a Qualtrics contact list](#create-a-qualtrics-contact-list).
* Use API to generate custom links. https://www.qualtrics.com/support/integrations/api-integration/common-api-use-cases/
* Add custom link to email in Power Automate
* Use a separate flow to add Qualtrics responses to an Excel sheet and an email. 

### Create a Qualtrics contact list

We have to do this step in order to generate custom survey links that we will email out to survey respondents later. We need custom survey links to know who the respondent is. If we don't care to know who the respondent is, then we can just embed an anonymous link in an email and save a lot of hassle. 

#### Create the initial contact list

The first step is to manually create a contact list in Qualtrics. To do so

* Navigate to the [Lists](https://uthtmc.az1.qualtrics.com/iq-directory/#/POOL_4GzzubfTPaRp6g1/groups/lists) portion of the Qualtrics Directories page.

* Click `Create a list`, give the list a name, and click `Confirm`. Here, we are naming our list ``.

We can, of course, add contacts to our list manually, but we don't want to do that. That would mean manually maintaining our [SharePoint List](https://uthtmc-my.sharepoint.com/personal/michael_b_cannell_uth_tmc_edu/Lists/Test%20Team%20Directory/AllItems.aspx?env=WebViewList&origin=createList&viewid=fa96caf5%2D7ae5%2D4c05%2Db4f9%2Dba3f50194073) _and_ the Qualtrics contact list.

Instead, we want to update the Qualtrics list based on the value of the `Check-in` column in our [SharePoint list](https://uthtmc-my.sharepoint.com/personal/michael_b_cannell_uth_tmc_edu/Lists/Test%20Team%20Directory/AllItems.aspx?env=WebViewList&origin=createList&viewid=fa96caf5%2D7ae5%2D4c05%2Db4f9%2Dba3f50194073).

#### Add people to our Qualtrics contact list

We can use the [Create Contact API](https://api.qualtrics.com/f13aeb845e7a0-create-contact) to add new people to our contact list. For example, to add Brad to the contact list, we can use the following API call:

```
{
  "firstName": "Brad",
  "lastName": "Cannell",
  "email": "Michael.B.Cannell@uth.tmc.edu",
  "externalDataRef": "3",
  "unsubscribed": false
}
```

A couple of notes:

* Initially, the "externalDataRef" property is called "externalDataReference". For some, reason, "externalDataReference" doesn't work though. We had to figure this out on [Stack Overflow](https://stackoverflow.com/questions/63637415/qualtrics-contacts-api-extref). 

* If we keep calling this API, it will keep adding identical rows to the contact list. 

* We will learn how to call this API in a Power Automate `HTTP` step later.

#### Update our Qualtrics contact list

Remember, if keep calling the create contact API, it will keep adding identical rows to the contact list, and that isn't what we want. We will use the [List Directories API](https://api.qualtrics.com/d326cdc7e69ae-list-directory-contacts) to see who is already in our contact list. Then, we can add or update it as necessary. 

🔴 I wasn't able to get this to work right off the bat. To move things along, I'm going to manage the Qualtrics contact list manually. I'll try to figure out how to automate this later. The external reference ID in Qualtrics matches the ID in my [SharePoint List](https://uthtmc-my.sharepoint.com/personal/michael_b_cannell_uth_tmc_edu/Lists/Test%20Team%20Directory/AllItems.aspx?env=WebViewList)

### Create links

Use this API: https://api.qualtrics.com/573e3f0a94888-create-distribution

* Add `HTTP` step
  * Method = POST
  * URI = `https://uthtmc.az1.qualtrics.com/API/v3/distributions`
  * Headers
    * Content-Type = application/json
    * X-API-TOKEN = <get from Qualtrics>
  * Body = 

```
{
  "surveyId": "SV_0TVWcRTrN3EmOlE",
  "linkType": "Multiple",
  "description": "distribution 2023-02-25 00:00:00",
  "action": "CreateDistribution",
  "expirationDate": "2023-02-28 00:00:00", # Must be in this format 'yyyy-MM-dd HH:mm:ss'
  "mailingListId": "CG_1oA3s2iYEqSKQRD"
}
```

### Retrieve links

Use this API: https://api.qualtrics.com/573e3f0a94888-create-distribution

* Add `Parse JSON` step
 * Use this schema:

```
{
    "type": "object",
    "properties": {
        "result": {
            "type": "object",
            "properties": {
                "id": {
                    "type": "string"
                }
            }
        },
        "meta": {
            "type": "object",
            "properties": {
                "httpStatus": {
                    "type": "string"
                },
                "requestId": {
                    "type": "string"
                },
                "notice": {
                    "type": "string"
                }
            }
        }
    }
}
```

* Add `HTTP` step
  * Method = GET
  * URI = `https://uthtmc.az1.qualtrics.com/API/v3/distributions/<EMD from previous step>/links?surveyId=<Survey ID>`
  * Headers
    * X-API-TOKEN = <get from Qualtrics>

In testing, the URI was `https://uthtmc.az1.qualtrics.com/API/v3/distributions/@{body('Parse_JSON')?['result']?['id']}/links?surveyId=SV_0TVWcRTrN3EmOlE`

* * Add `Parse JSON` step
 * Use this schema:

```
{
    "type": "object",
    "properties": {
        "result": {
            "type": "object",
            "properties": {
                "elements": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "contactId": {
                                "type": "string"
                            },
                            "transactionId": {},
                            "link": {
                                "type": "string"
                            },
                            "exceededContactFrequency": {
                                "type": "boolean"
                            },
                            "linkExpiration": {
                                "type": "string"
                            },
                            "status": {
                                "type": "string"
                            },
                            "lastName": {
                                "type": "string"
                            },
                            "firstName": {
                                "type": "string"
                            },
                            "externalDataReference": {
                                "type": "string"
                            },
                            "email": {
                                "type": "string"
                            },
                            "unsubscribed": {
                                "type": "boolean"
                            }
                        },
                        "required": [
                            "contactId",
                            "transactionId",
                            "link",
                            "exceededContactFrequency",
                            "linkExpiration",
                            "status",
                            "lastName",
                            "firstName",
                            "externalDataReference",
                            "email",
                            "unsubscribed"
                        ]
                    }
                },
                "nextPage": {}
            }
        },
        "meta": {
            "type": "object",
            "properties": {
                "httpStatus": {
                    "type": "string"
                },
                "requestId": {
                    "type": "string"
                }
            }
        }
    }
}
```

Finally, email out the link.

Mostly working flow here: https://make.powerautomate.com/environments/Default-7b326d24-41ad-4f57-bc60-89e4a6ac721b/flows/4bcd446e-33a2-4923-b72a-8aa676490e26/details. This flow works. It sends a personal link to each person in a distribution list. The piece I haven't really figured out yet is how to keep the Qualtrics contact list synced with my SharePoint list.
