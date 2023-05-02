## What this page is

Documentation on how to filter the [Learning Hub Calendar project](https://github.com/orgs/NCEAS/projects/5) that uses the Roadmap feature.

The default view is [Training Events by Year](https://github.com/orgs/NCEAS/projects/5/views/1), which shows all issues that are open, sorted by `Start Date`, and has the zoom level set to "Year". 

There is a second view called [Training Events by Month](https://github.com/orgs/NCEAS/projects/5/views/2), which shows all issues, sorted by `Start Date`, and has the zoom level set to "Month".

**Additional resource:** [GitHub documentation on filtering projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/filtering-projects)

## Helpful filters

* `is:open` or `-status:Done` to remove issues that are closed or have a status of "Done"
* `label:{label name}` to filter for events with a specific label e.g. `label:coreR` would only return issues with a `coreR` label
    * Syntax for multiple labels: `label:{label name}, {label name}, {label name}` e.g. `label:coreR, LTER` would return issues with a coreR or a LTER label
* To filter by multiple fields, just add a space between each field e.g. `status:Tentative label:coreR` would return issues that have a status of Tentative (meaning the event is in the planning stages) and a label of coreR
* To filter by a specific date period use the `start-date` and `end-date` fields in combination with `boolean` operators (e.g. `<`, `>`, `<=`, `>=`). We believe you need to use the `boolean` operators otherwise the field assumes `==` and will likely return nothing.
    * e.g. `start-date:>=@today end-date:<="2023-05-25"` returns issues that have a "Start Date" that is greater than or equal to today's date and with an "End Date" that is less than or equal to May 25, 2023. AKA it will return issues that are in between these start and end dates

## Troubleshooting

* If you're not seeing any issues and you know your filters are correct try:
    * Adjusting the Zoom level (there are three zoom levels: Month, Year, Quarter)
    * Click "Today" to scroll to today's date
* Make sure the "Date Fields" have "Start Date" selected under the heading "Start date" and that "End Date" is selected under "Target date"
* Make sure the view is sorted by the right field. We currently have the default set to "Start Date"
