This wiki page is about using emails as inputs and outputs to Power Automate flows.

## Send an email (V2)

### Add HTML to the body

Trying to embed my form as an iframe. When I left off, this website post looked sort of promising: https://powerusers.microsoft.com/t5/Building-Flows/Embed-iframe-into-Send-an-email-V2-not-working/td-p/568093

Currently, it isn't possible to embed iframes in Outlook emails. I'll just have to use a link instead.

Add a style tag to the email body like this.

```
<style>
  .form-link {
    text-align: center;
  }
</style>
```