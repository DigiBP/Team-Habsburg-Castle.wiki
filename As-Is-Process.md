## As Is process
![asis](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AsIs.PNG "asis process")

We have used different scenarios and add-ons in order to digitalize the process. We have created the following:

PharmacyBot: Using a dialogflow and an integromat scenario we have created a chatbot for pharmacists, physicians to order medicinal products.

Forms: For normal customers we have digitalized the above mentioned form that the pharmacy assistant will complete. 

OCR: Prescriptions can be added to our process by a scenario using OCR and integromat. Prescriptions are automatically analyzed and the variables are imported.

DMN: We use a DMN table to decide whether or not a product is manufacturable. 

AMBV risk Calculator: In order to calculate which laboratory to use, we need a AMBV risk value. To calculate this value, we have used an integromat scenario. 

### Step One: Define order type
![stepOne](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/stepone.PNG "Step One")
When a new process instance is started, the user decides whether to fill out the entry form in the traditional way or with the PharmacyBot.
