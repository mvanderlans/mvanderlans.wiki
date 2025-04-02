## Usage Based Products in CPQ
Salesforce CPQ and Salesforce Billing let you manage usage-based products with either consumption schedules or price schedules.

Required Fields for a Product to work with a Consumption Schedule: 
* Subscription Pricing: Fixed Price
* Charge Type: Recurring
* Billing Type: Arrears
* Subscription Term populated
* Billing Frequency populated

### Consumption Schedules
Salesforce uses consumption schedules to group consumption rates. Your consumption schedule defines the unit of measurement and rating method for all of the schedule's rates. A consumption rate’s lower bound represents the lowest quantity of usage that fits within the rate. A consumption rate’s upper bound is up to but not including the highest quantity of usage that fits within the rate. Lower bounds are inclusive, and upper bounds are exclusive. To set an unlimited upper bound for the last tier, set the upper bound to null.
<br>**Example:** 
* Rate 1: 1–251 units at .50 per unit
* Rate 2: 251–501 units at .40 per unit
* Rate 3: 501–750 units at .30 per unit
<br>**Limits:**
* A consumption schedule can include up to 100 product consumption schedules
* A product can include up to 100 product consumption schedules

## Consumption Schedule Data Flow
1. Create a Consumption Schedule to define Price per Usage by unit of measure
2. Associate the Consumption Schedule to a Usage Product through a 'Product Consumption Schedule' junction object
3. When the Usage Product is Quoted, CPQ generates a quote line consumption schedule and quote line consumption rate
4. When the Quote is Contracted, CPQ generates unique consumption schedules and rates for the resulting subscriptions
<br>**Note:** Consumption schedules, consumption rates, and product consumption schedules are Salesforce objects. Quote line consumption schedules, order product consumption schedules, and subscription consumption schedules are Salesforce CPQ objects.

<br>![image](https://github.com/user-attachments/assets/bf84929b-2b30-4931-88c2-019ab2127880)

## Setup
* Usage Based Pricing needs to be enabled via CPQ package setting
* Users need CRED access to the following objects: 
  * Consumption Schedule
  * Order Product Consumption Schedule
  * Order Product Consumption Rate
  * Quote Line Consumption Schedule
  * Quote Line Consumption Rate
  * Subscription Consumption Schedule
  * Subscription Consumption Rate
* Quantity for a Usage Product will only ever be 1 or can be amended/terminated to 0 on an upgrade
* Products with Consumption Schedules are able to be renewed, generating a quote line with a consumption schedule
* Consumption Schedule and Rates can be viewed and edited in the Quote Line Editor. Package setting for 'Allow Inline Edits' lets the user updated the upper bound, lower bound, and price fields
<br>**Note:** Consumption Based Products cannot be Contracted through the Opportunity. The Quote must be contracted to an Order / Order Products which then generates and Contract / Subscription. Without major changes to GitHub processes, this functionality would only be compatible with Metered Opportunities/Quotes. Contracting on the Opportunity will fail if any of the Order Products are linked to Consumption Schedules.

## Links
[Consumption Rate Fields
](https://help.salesforce.com/s/articleView?id=sales.cpq_consumption_rate_fields.htm&type=5)
<br>[Consumption Schedule Fields
](https://help.salesforce.com/s/articleView?id=sales.cpq_consumption_schedule_fields.htm&type=5)
