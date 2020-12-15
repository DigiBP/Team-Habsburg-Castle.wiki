## Background
If an order is being approved for manufacturing, the next step requires the calculation of a number that will decide about the form of manufacturing, the so-called “AMBV Risk Value”.

Lies this value under 100 the order can be produced in the pharmacy laboratory, but as soon as the calculated value reaches a sum of 100 or above, the drug must be manufactured in a cleanroom laboratory.

That’s why our automated process needs an integrated calculator that assigns to every option a pre-defined factor (1 to 5), multiplies each selected factor to a result value, which is then being delivered as output value to the next process step.
![criterias](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_1.PNG "criterias")

## AMBV Risk Value calculation procedure example
![calculation](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_2.PNG "calculation")

## Google sheet for calculation
As Google Sheets might be easily integrated within an Integromat scenario, we can prepare a sheet to perform the actual calculation of the “Risk Value”. For this step, you need to work with “If-Statements” to assign the possible enum choices to the corresponding factor. Also, it is recommended to work with multiple sheets to separate the basic concepts and the customer selected input values we want to modify every time the service task has been scheduled. See the following screenshot as an additional explanation to understand how the Google Sheet should be developed.

![googlesheet](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_3.PNG "googlesheet")

## Integrating Service Automation
### Step 1: Order choices Camunda
Being able to integrate the automated calculator, we need to provide the possible order choices within the Camunda Modeler as enums.

![camunda](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_4.PNG "camunda")


### Step 2: Integromat
The defined options may now be selected within the human tasks. So far so good, but for every provided enum option, we need to define a fixed value for the necessary calculation. This can be done, by integrating an Integromat scenario like this one:

![scenario](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_5.PNG "scenario")

1. Set a custom webhook to set a Webhook-name and to get the needed URL for the needed POST-method.

2. Create a link to the Google Sheet, where the actual value-calculation will take place, as we’ve learned within the Moodle course. As we are updating the input options every time the human task (enum choices) in our process has been done, we need to select the type “Update a Row”. Select the Spreadsheet of your Google Connection and select also the actual sheet and row number you want to modify the updated values by the POST request. As the option to include headers has been also selected correctly you need to assign the variables (red font) to the specific row.

![variables](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_6.PNG "variables")

3. After a row has been updated we still need to get the calculated risk value as result out of our sheet. So another step within Integromat is needed – Google Sheets “Get a Cell”. Again, select the sheet which includes the needed value and define the cell number the value has to be provided from.

![getCell](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_7.PNG "getCell")

4. Then you link the Tools-field, as a next step within the scenario, to set the calculated excel-result as a clean variable.

5. With the last link, we provide a Webhooks response to provide the value of the set variable into our Camunda model. The data transfer for the value is being performed by JSON. Your Integromat Scenario is finished now.

![Webhook](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_8.PNG "Webhook")

Ensure within the Camunda model, that the specific process tasks we want to integrate service, are defined as service tasks and “Connector” has been selected within the Implementation details. Define also the needed “Input Parameters” and ensure to use, within this service task, the method “POST”.

![POST](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_9.PNG "POST")

As we have been able to create an Integromat scenario that we can use for both needed steps within our process, we might copy and paste our first service tasks and do some small adaptions. The most important step is to change the method-type in this task to “GET” and to define our “Output Parameter”.

![Output](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/AMBV_10.PNG "Output")

### Sequence flow
Our process receives now the calculated “AMBV Risk Value”, which tells us what kind of laboratory the process flow has to go next. To ensure the right decision path, we need to define an “Expression” on both possible sequence flows to provide our criteria:
Risk Value < 100 	: 	${AMBVriskValue<100}
Risk Value >=100 	: 	${AMBVriskValue>=100}
Now our automated calculation has been successful and the next human task can be performed.
