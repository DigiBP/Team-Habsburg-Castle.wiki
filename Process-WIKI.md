## Background
A Pharmacy in Zurich produces many “Magistral- rezepturen”, which are medications produced individually for a specific patient. This particular pharmacy has two different laboratories; one is for smaller productions that are not critical and therefore can be produced in the pharmacy laborator. On the other hand productions that are more sensitive must be produced in the clean-room laboratory environment. Whether a production is critical or not is defined by the law and will be discussed in a further chapter. 
In Rubrik A, the order-entry form can be filled in by any employee from the pharmacy.
In Rubrik B-D, the pharmacist decides, whether a production can be done within the company or not, and if it can be done within the company he or she decides in which laboratory the production will be done. This decision is supported by a so-called AMBV-calculator, defined by the swiss law (Arzneimittelbewilligungsverordnung).
In Rubrik E-F, the billing and shipping is documented.

![ProcessImage](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/process_1.PNG "process image")


Reasoning:
1. Existing (manual) process;
2. Pharmaceutical context;
3. Group member with insight;
4. Different paths (decisions), rules, members (actors) participate in the process.
5. Possibility to program the AMBV – Calculator

Benefits:
1. Digitalization of existing, manual Business Process;
2. Manual Form can be digitized;
3. Real world example;
4. Manual decisions replaced;
5. Potential improvements for the client.

Illustrations of the process:

![pictures](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/process_2.PNG "process pictures")

## As-is process
We first created the as-is process in order to show what activities and roles there are. 

![asIs](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/process_3.PNG "asIs")

Actors:
1. Apotheker (Pharmacist)
2. Pharma-Assistentin (Pharmaceutical technical assistant)
3. Auszubildende (Trainee)

Activities:
1. Filling out order-entry form.
2. Decide if production can be done.
3. Decide where to produce the medication.
4. Produce the medication.
5. Do the billing and shipping.

We started to brainstorm on the different parts of the process and how we can digitalize them:

![addBrainstorm](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/process_4.PNG "addBrainstorm")

## To-be process
![addBrainstorm](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/process_5.PNG "addBrainstorm")

We have used different scenarios and add-ons in order to digitalize the process. We have created the following:

PharmacyBot: Using a dialogflow and an integromat scenario we have created a chatbot for pharmacists, physicians to order medicinal products.

Forms: For normal customers we have digitalized the above mentioned form that the pharmacy assistant will complete. 

OCR: Prescriptions can be added to our process by a scenario using OCR and integromat. Prescriptions are automatically analyzed and the variables are imported.

DMN: We use a DMN table to decide whether or not a product is manufacturable. 

AMBV risk Calculator: In order to calculate which laboratory to use, we need a AMBV risk value. To calculate this value, we have used an integromat scenario. 