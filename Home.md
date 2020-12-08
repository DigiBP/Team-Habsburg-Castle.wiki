## # PharmacyBot – WIKI

### ## Background
We decided to use a PharmacyBot to place orders. In order to do so, we have used Dialogflow and an Integromat scenario. The PharmacyBot is used by professionals (e.g. pharmacist, physicians etc.). Customers without medical backgrounds can still order the traditional way. The pharmacy assistant regularly checks for incoming orders using the PharmacyBot.

### ## Dialogflow Scenario
We have defined four simple intents and six entities that we need to collect. There are other entities that we need. But these are already defined by the system.

![entities](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/pharmacyBot_1.PNG "Entities")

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
