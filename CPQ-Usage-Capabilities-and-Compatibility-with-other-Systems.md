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

## System Mockup
![Screenshot 2025-04-02 at 3 12 58 PM](https://github.com/user-attachments/assets/5f0e6441-6f1c-4408-afde-03c2b13d055e)
![Screenshot 2025-04-02 at 3 13 07 PM](https://github.com/user-attachments/assets/3f336a36-8748-465b-97a5-de51b464e76a)
![Screenshot 2025-04-02 at 3 13 15 PM](https://github.com/user-attachments/assets/919b3974-d0ed-4b70-8b6b-a808fd2b143b)
![Screenshot 2025-04-02 at 3 13 46 PM](https://github.com/user-attachments/assets/36fb3161-1d81-4fab-9492-7ee14a14a5e4)
![Screenshot 2025-04-02 at 3 08 20 PM](https://github.com/user-attachments/assets/7953eaff-30ae-4d6f-8b29-1fff8c1867d7)
![Screenshot 2025-04-02 at 3 13 28 PM](https://github.com/user-attachments/assets/e9d0fb81-b40f-43e7-b058-2bd3b3d26ad8)
