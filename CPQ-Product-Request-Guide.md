## Products in Salesforce CPQ
The Product (Product2) object in Salesforce is used to create and manage the GitHub Product catalog. A record is created on this object for each SKU that needs to be quoted, configured, and sold in Salesforce.

Below you will find documentation on translating 'SKU Request' issues into functioning Products in CPQ:

| SKU Request Issue  | CPQ Production Function |
| -------- | ------- |
| Product Name  | Maps directly to Product Name 'Name' field   |
| Description | Maps directly to the Product Description 'Description' field |
| SKU    | Maps directly to the Product Code 'ProductCode' field |
| List Price    | To be inserted in the List Price 'UnitPrice' field on the related Price Book Entry record. <br> Reference 'List Price' Section |
| Is List Price Editable? | Set Price Editable 'SBQQ__PriceEditable__c' to True/False|
| Is Prorated? | Reference 'Proration' Section |
| Additional Price Details | Reference 'Additional Price Details' Section - Change to If other than List Price, any other parameter that influences pricing? Please include more details. |
| Nonstandard Discounting Rules | Reference ' Nonstandard Discounting Rules' Section - Is product discountable? Change wording |
| Product/SKU Family | Maps directly to the SKU Family 'SKU_Family__c' picklist|
| Is License? | Set Is License 'Is_License__c' to True/False|
| Is Seat? | Set Is Seat 'Is_Seat__c' to True/False|
| Is Renewable? | If yes, set the Subscription Type 'SBQQ__SubscriptionType__c' Picklist to 'Renewable' <br> If no, set the Subscription Type 'SBQQ__SubscriptionType__c' Picklist to 'One-Time' |
| Standalone, Bundle, Add On?| If Standalone or Bundle, set Component 'SBQQ__Component__c' to False <br> If Add On, set Component 'SBQQ__Component__c' to TRUE |
| Billing Entity Type | Maps directly to the Billing Entity Type 'Billing_Entity_Type__c' picklist |
| (If Add On) Parent Product | Reference 'Add On Products' Section |
| (If Add On) Quantity Guidelines | Reference 'Add On Products' Section |
| (If Add On) Is Automatically Renewed? | Reference 'Add On Products' Section - Remove |
| ARR Guidance | Not Standardized |
| Approval Matrix Changes / Rules | Not Standardized - Remove |
| Quote Template Guidelines / Changes to the T&C(s) | Not Standardized |
| Nonstandard Business Guidance | Not Standardized - Remove |

## List Price
All Products in Salesforce need to have a Price Book Entry record associated to them to be usable in CPQ. Without an active Price Book Entry, the Products will not be selectable for a Quote. To create a Price Book Entry for the new SKU:
1. Navigate to the Product record that you've created for the new SKU
2. Select the 'Related' tab and scroll down to the Price Books related list
3. Select the 'Add Standard Price' button. Populate the List Price from the issue in the List Price field. Ensure that Active is TRUE and Use Standard Price is FALSE

## Proration
Handling Proration for Products differs depending on the Product Family that the SKU being created falls within. 

### Professional Services
To prevent a Professional Services SKU from being prorated: 
* Set the Subscription Pricing 'SBQQ__SubscriptionPricing__c' to null
* Set the Subscription Type 'SBQQ__SubscriptionType__c' to One-Time

### Metered Forecasting
Voiding proration for Metered Forecasting SKUs is handled in a Price Rule.
To prevent a Metered Forecasting SKU from being prorated: 
1. Navigate to the 'Ignore Prorate Multiplier (ver Spring 20') Price Rule
2. Select one of the existing Price Condition records and use the Clone button
3. On the new record, replace the text in the 'Filter Value' field with the Product Code for the new SKU being created and Save.

## Additional Price Details
Certain products in the GitHub catalog have dynamic pricing that changes based on the Region, Offering Sub-Type, and/or Catalog Quote Line field values. These products will typically have a $0 List Price in the Price Book Entry and have their List Price managed through Pricing Container 'Pricing_Container__c' records. Each Pricing Container record houses a List Price based on the Region, Offering Sub-Type, and/or Catalog populated on the record. The Pricing Container object has a many-to-one relationship with the Product object, so multiple Pricing Container records can be created for each SKU to house different potential List Prices.
To create Pricing Container records for a new SKU: 
1. Review the Price Rules with the 'Pricing Container - ' prefix to determine which rule will populate your List Price on your Products.
2. Based on the Rule required, populate any of the necessary fields including List Price, Product (Lookup), Region, Catalog, Offering Sub-Type. Ensure that the Active checkbox is set to TRUE.
3. Depending on the volume of Pricing Containers needed, these records can be easily data loaded via Inspector. Reference 'Product and Related Object Load Template' link at the bottom of the wiki.

## Nonstandard Discounting Rules
Potential Discounting Scenarios and Solutions: 
If Product Should not be Discountable:
- Set the Non Discountable 'SBQQ__NonDiscountable__c' field to TRUE. This will prevent the SKU from the having the Additional Discount Quote Line field edited in the Quote Line Editor

## Add On Products
If the Product is an Add On, Product Option records will need to be created to link the SKU to the Parent Product. When configuring the Product Option, the Optional SKU is the Add On Product and the Configured SKU is the Parent Product.

Quantity Guideline Requirements for Add On Products can be solved for within Product Option records: 
- A minimum or maximum quantity can defined in the 'Min Quantity' and 'Max Quantity' field respectively
- Edit ability for the Quantity can defined in the 'Quantity Editable' checkbox
- The default Quantity for the Product in the Bundle can defined in the 'Quantity' field
- If the Quantity of the Add On SKU should always match the Quantity of the Bundle Parent, set the 'Type' field to Component
- If the Quantity of the Add On SKU should always be independent of the Bundle Parent, set the 'Type' field to Accessory or Related Product

Auto Renewal - TBD

## Renewal Guidance
TBD

## Product and Related Object Template
[Data Load Template Link](https://docs.google.com/spreadsheets/d/122xV140DDCUhe0HVK5ijuSvhbjnSqZhdo8Volf-qTAk/edit?gid=1326320254#gid=1326320254)


