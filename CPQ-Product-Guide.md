## Products in Salesforce CPQ
The Product (Product2) object in Salesforce is used to create and manage the GitHub Product catalog. A record is created on this object for each SKU that needs to be quoted, configured, and sold in Salesforce.

Below you will find documentation on translating 'SKU Request' issues into functioning Products in CPQ:

| SKU Request Issue  | CPQ Production Function |
| -------- | ------- |
| Product Name  | Maps directly to Product Name 'Name' field   |
| Description | Maps directly to the Product Description 'Description' field |
| SKU    | Maps directly to the Product Code 'ProductCode' field |
| List Price    | To be inserted in the List Price 'UnitPrice' field on the related Price Book Entry record. <br> More details below. |
| Is List Price Editable? | Set Price Editable 'SBQQ__PriceEditable__c' to True/False|
| Is Prorated? | More Details Below |
| Additional Price Details | More Details Below |
| Nonstandard Discounting Rules | More Details Below |
|Product/SKU Family | Maps directly to the SKU Family 'SKU_Family__c' picklist|
|Is License? | Set Is License 'Is_License__c' to True/False|
|Is Seat? | Set Is Seat 'Is_Seat__c' to True/False|
|Is Renewable? | If yes, set the Subscription Type 'SBQQ__SubscriptionType__c' Picklist to 'Renewable' <br> If no, set the Subscription Type 'SBQQ__SubscriptionType__c' Picklist to 'One-Time' |
|Standalone, Bundle, Add On?| If Standalone or Bundle, set Component 'SBQQ__Component__c' to False <br> If Add On, set Component 'SBQQ__Component__c' to TRUE |
| Billing Entity Type | Maps directly to the Billing Entity Type 'Billing_Entity_Type__c' picklist |
| (If Add On) Parent Product | More Details Below |
| (If Add On) Quantity Guidelines | More Details Below |
| (If Add On) Is Automatically Renewed? | More Details Below |
| ARR Guidance | More Details Below |
| Approval Matrix Changes / Rules | More Details Below |
| Quote Template Guidelines / Changes to the T&C(s) | More Details Below |
| Nonstandard Business Guidance | More Details Below |

## List Price
All Products in Salesforce need to have a Price Book Entry record associated to them to be usable in CPQ. Without an active Price Book Entry, the Products will not be selectable for a Quote. To create a Price Book Entry for the new SKU:
1. Navigate to the Product record that you've created for the new SKU
2. Select the 'Related' tab and scroll down to the Price Books related list
3. Select the 'Add Standard Price' button. Populate the List Price from the issue in the List Price field. Ensure that Active is TRUE and Use Standard Price is FALSE

## Proration
Handling Proration for Products differs depending on the Product Family that the SKU being created falls within. 

### Professional Services
Professional Services SKUs are not Contracted in Salesforce meaning that there will be no Subscriptions generated in CPQ from Professional Services Quote Lines. To prevent a Professional Services SKU from being prorated: 
* Set the Subscription Pricing 'SBQQ__SubscriptionPricing__c' to null
* Set the Subscription Type 'SBQQ__SubscriptionType__c' to One-Time

### Metered Forecasting
Metered Forecasting SKUs are contracted in Salesforce meaning that Subscriptions will be generated from the Quote Lines. Because of this, the Subscription fields on the Product need to be populated, and voiding Proration is handled in a Price Rule.
To prevent a Metered Forecasting SKU from being prorated: 
1. Navigate to the 'Ignore Prorate Multiplier (ver Spring 20') Price Rule
2. Select one of the existing Price Condition records and use the Clone button
3. On the new record, replace the text in the 'Filter Value' field with the Product Code for the new SKU being created and Save.

## Additional Price Details
Certain products in the GitHub catalog have dynamic pricing that changes based on the Region, Offering Sub-Type, and/or Catalog Quote Line field values. These products will typically have a $0 List Price in the Price Book Entry and have their List Price managed through Pricing Container 'Pricing_Container__c' records. Each Pricing Container record houses a List Price based on the Region, Offering Sub-Type, and/or Catalog populated on the record. The Pricing Container object has a many-to-one relationship with the Product object, so multiple Pricing Container records can be created for each SKU to house different potential List Prices.
To create Pricing Container records for a new SKU: 
1. Review the Price Rules with the 'Pricing Container - ' prefix to determine which rule will populate your List Price on your Products.
2. Based on the Rule required, populate all of the necessary fields including

