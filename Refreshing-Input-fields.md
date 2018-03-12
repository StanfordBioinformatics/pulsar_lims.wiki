## Overview
When filling out a form, there are often selection input fields containing items from another model. A selection can become stale, in which case it should be refreshed in order to allow the user to continue without having to retype all form inputs due to a manual, full-page refresh. 

Why might the selection items become stale? As an example, the Biosample model links to the Donor model and the donor is a required input field. When entering a new biosample, the user will need to select the right donor. If the donor that is needed doesn't appear in the donor selection list, then the user will need to open a new tab, go to the Donors page, and add a new donor record. Then, the user can switch back to the other tab, and in order for the new donor to appear in the donor selection list, we can add some logic to allow the user to refresh this selection list. 

## How Pulsar implements refreshing an input field
If you guessed AJAX, then you'd be correct. A refresh icon is added right after any label tag that has the class "refresh". This icon tag of the label will also have the class "refresh", and this all happens in application.js:

```
$("label.refresh").after('<i class="refresh fa fa-refresh"></i>')
```