**Quick Resources**
[CDRS FHIR Mapping tables](https://docs.google.com/spreadsheets/d/1ku9VnnK8EDuDVjP6UAMPYIA8KCRQO4OLKFTqDrK5Fyk/edit?usp=sharing)

Death Data Hub is a API Gateway-like entity where data related to decedents can be routed to appropriate node(s). This wiki page(s) will describe the technical aspect of Death Data Hub project. 

Please use the side bar to navigate between pages.

For general description of Death Data Hub, please refer to https://gt-health.github.io/Death_Data_Hub/

Our initial Death Data Hub reads data from EHR FHIR server and display on ME/C user's view (see the diagram below).
![Initial DDH Architecture](https://github.com/gt-health/Death_Data_Hub/blob/master/docs/DeathReport_APIs-2.png)

Currently, we are connecting to VA Lighthouse and GT-FHIR server to pull the patient data. Viewer is still in progress on patient data presentation. We are expecting the FHIR server to conform to Argonaut profiles. Servers are also in progress, and more resources will be available in the future.