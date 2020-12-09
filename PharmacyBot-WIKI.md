## Background
We decided to use a PharmacyBot to place orders. In order to do so, we have used Dialogflow and an Integromat scenario. The PharmacyBot is used by professionals (e.g. pharmacist, physicians etc.). Customers without medical backgrounds can still order the traditional way. The pharmacy assistant regularly checks for incoming orders using the PharmacyBot.

## Dialogflow Scenario
We have defined four simple intents and six entities that we need to collect. There are other entities that we need. But these are already defined by the system.

![entities](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_1.PNG "Entities")


![overview](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/project_coordination/overview.PNG "Project Overview")

The created scenario uses all these entities:

![used_entities](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_2.PNG "Used Entities")

And has been trained with several different training phases:

![training_phases](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_3.PNG "Training Phases")

As the names of our products are quite specific, we have trained the model on only a few. These are the current limitations:

![limitations](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_4.PNG "Limitations")

In the end, the bot returns a short conclusion of the order:
 
![confirmation](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_5.PNG "confirmation")

Hereby is a short summary of what the bot is able to process:

![summary](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_6.PNG "summary")

## Integromat Scenario
We used a webhook to process the data from dialogflow. We then added a google-sheet in order to collect the data. We chose “update a row” to deliver the inputs from dialogflow. 

![scenario1](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_7.PNG "Scenario1")

![spreadsheet](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_8.PNG "Spreadsheet")

We use a simple sheet with a head and store the different values within the corresponding cells. 

![variables](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_9.PNG "Variables")

For the delivery to the Camunda modeler, we have created a second scenario, using a google-sheet “Get Range Value” that we transform into the needed variables. This is done using “tools – set multiple variables” that are then delivered via webhook response.


![scenario2](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_10.PNG "Scenario2")

Within the tools, we define the variables using the names that correspond to our form within the Camunda modeler. Except for the variable “ProductName” we use only one field per variable. 

![tools](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_11.PNG "Tools")

The response of the webhook is then sent accordingly:

![response](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_12.PNG "Response")
