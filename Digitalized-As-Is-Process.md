## Digitalized As Is process
![asis](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AsIs.PNG "asis process")

We have used different scenarios and add-ons in order to digitalize the process. We have created the following:

PharmacyBot: Using a dialogflow and an integromat scenario we have created a chatbot for pharmacists, physicians to order medicinal products.

Forms: For normal customers we have digitalized the above mentioned form that the pharmacy assistant will complete. 

OCR: Prescriptions can be added to our process by a scenario using OCR and integromat. Prescriptions are automatically analyzed and the variables are imported.

DMN: We use a DMN table to decide whether or not a product is manufacturable. 

AMBV risk Calculator: In order to calculate which laboratory to use, we need a AMBV risk value. To calculate this value, we have used an integromat scenario. 

### Step 1: Define order type
![stepOne](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepone.PNG "Step One")
When a new process instance is started, the user decides whether to fill out the entry form in the traditional way or with the PharmacyBot.

### Step 2: Fill in order form
![stepTwo](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepTwo.PNG "Step Two")
When the traditional way is chosen, the user fills in the order form that contains all the needed information for the order.

### Step 3: Assess order
![stepThree](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepThree.PNG "Step Three")
Within the next step, the pharmacist assesses the incoming order. There is a check for completeness and some checks considering the manufacturability. The results of this activity are processed by a DMN table. 

### Step 4: AMBV risk value
![stepFour](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepFour.PNG "Step Four")
The calculation of the AMBV risk value is a scenario by itself and it has an own wiki. In short, the pharmacists assess the risk of the medicine that they produce. They do this by completing a form that they push onto the integromat-scenario where the value is calculated and delivered directly into the decison node. Depending on the outcome, the medicine produced in the pharmacy laboratory or the clean laboratory. 

### Step 5: Laboratory production
![stepFive](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepFive.PNG "Step Five")
The medicine is now ready to be produced within the laboratories. These are mostly manual tasks. But there are some forms that need to be completed for traceability and audit purposes (). Additionally, we have added some simple calculation to be able to compute the prize for the production of the medicine. 

### Step 6: Finalization of laboratory production
![stepSix](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepSix.PNG "Step Six")
Additionally, we have added some simple calculation to be able to compute the prize for the production of the medicine. As a last step, the pharmacist releases the medicine by ticking a box to confirm all steps have been performed accordingly.  

### Step 7: Complete billing
![stepSeven](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepSeven.PNG "Step Seven")
The billing is quite straightforward. Either the customer is billed directly (by using the above mentioned calculation). Or the bill is directly sent to the insurance company. 

### Step 8: Shipping
![stepEight](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepEight.PNG "Step Eight")
There are different ways of delivering the product. We hereby only document the most common way, the pick up. A customer is asked to pick up his medicine (mostly by phone). The customer is then reminded after a week if the medicine has not been picked up. 

### Step 9: Documentation
![stepNine](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepNine.PNG "Step Nine")
As a final step, the documentation is completed. We hereby would like to mention, that we have tried to create a calculation of the profit that is gained by producing the medicine. With this, and hopefully a lot of profit, our process ends. 