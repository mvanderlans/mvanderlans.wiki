Outreach - Set Lead Source default to SDR Cold Call - Set Lead Source as 'Prospecting: SDR Cold Call' if the lead is created from Outreach.

Campaign Member After Save Flow: when a Campaign member is created or edited, check if the campaign member is related to a Contact. If so, update the Campaign Most Recent field on the Contact to the campaign associated to the campaign member

When Opportunity Products are created on an Opportunity, if one the associated Products is a Partner Demo SKU, the Lead Source on the Opportunity is updated to 'Partner: NFR Demo Licenses

If a Lead is created by a Customer Success Manager and the Lead Source is 'CSQL', the system will create a Campaign Member record linking the Lead to a CSM CSQL Campaign

Leads are created by Marketo, Outreach. Marketo is the likely scope with campaigns. Also maybe Eloqua?

Field Mapping for Marketo to Leads here: https://github.com/github/salesforce/blob/master/force-app/prospects-composite-api/classes/ProspectDataService.cls

Lead Source Service Class: https://github.com/github/salesforce/blob/4173f9e68b27ba7c206a080bdfe74634d91b4d0e/force-app/main/default/classes/LeadSourceService.cls