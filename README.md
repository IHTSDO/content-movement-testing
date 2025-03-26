# content-movement-testing
Allows external organisation to test for content movement within International SNOMED CT in the current authoring cycle, via a set of ECL statements.

Each ECL statement is run against the current authoring state (MAIN) and against the previous International release, and the two sets of results are compared.

## Alert levels
Each run produces an overall alert level, keyed to the amount of content movement detected.   The level for each ECL statement is the highest level reached by any of its alerts, the level for a category is the highest of its ECL statements, and the overall level is the highest of all.   Alerts may be configured per ECL statement.

An ECL statement that fails to run is given alert level 10, since it cannot show what has moved.

## Folder Structure
    <folder> - Organisation. For example "uk-nhs".  The name of this folder is passed to the report when it is run.
      <folder> - Category.  For example "procedures" - each folder at this level will appear in a separate tab in the final report.
        <filename.json> - each json file will contain an ECL statement that is designed to detect if the model has been changed in a particular section of content

The recipients of the report and the alert level at which they are notified are held privately by SNOMED International, and are not stored in this repository.

## ECL File
    {
        "name": "Xrays using contrast",
        "ecl": "<< 168537006 |Plain X-ray (procedure)| : { 260686004 |Method (attribute)| = 312254007 |Plain X-ray imaging - action (qualifier value)|, 424361007 |Using substance (attribute)| = 419098001 |Radiographic imaging contrast media (substance)| }",
        "alertNew": { "count": 10, "setLevel": 3 },
        "alertInactive": { "count": 5, "setLevel": 4 },
        "highUsageAlertInactive": { "count": 1, "setLevel": 7 },
        "alertMovedOut": { "count": 1, "setLevel": 7 },
        "alertMovedIn": { "count": 3, "setLevel": 6 },
        "highUsageAlertMovedOut": { "count": 1, "setLevel": 9 },
        "highUsageAlertMovedIn": { "count": 1, "setLevel": 9 }
    }

Only "ecl" is required.  If "name" is omitted, the filename (without .json) is used.

In this configuration the count is the number of concepts meeting that condition that will result in the alert level being set to the value shown by 'setLevel'. Any alert, count or setLevel that is not given takes the default shown below. The types of alert are as follows:

| Item | Default count | Default level | Meaning |
| --- | --- | --- | --- |
| alertNew | 1 | 1 | Detects newly created concepts appearing in this ECL selection |
| alertMovedIn | 1 | 4 | Detects concepts that have previously existed, but due to changes in modelling, are now captured by this ECL selection when they were not previous included |
| alertInactive | 1 | 5 | Detects concepts previously appearing in this ECL selection, that have been inactivated in this authoring cycle |
| highUsageAlertMovedIn | 1 | 6 | As per alertMovedIn,  but triggered when the concepts appear in the 'high usage' list |
| highUsageAlertInactive | 1 | 7 | As per alertInactive, but triggered when the concepts appear in the 'high usage' list |
| alertMovedOut | 1 | 8 | Detects when concepts remain active, but due to changes in modelling, are no longer captured by this ECL selection |
| highUsageAlertMovedOut | 1 | 10 | As per alertMovedOut, but triggered when the concepts appear in the 'high usage' list |

## Report Output

The report is produced as a GoogleSheet.  When the overall alert level reaches the level agreed with an organisation, an email is sent to its recipients with a link to the GoogleSheet.  The GoogleSheet can be opened and edited by anyone who has the link, and a Google account is not required.

The Summary tab shows the overall alert level and what triggered it, followed by the counts and alert level for each category.  There is a tab for each category, with a row per ECL statement.   Two further tabs list the concepts created and inactivated in this authoring cycle, with an indicator if a concept has been identified as 'high usage', and for inactivated concepts the inactivation reason and historical associations.
