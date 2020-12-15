# Description of the implemented workflow

Handwritten prescription often require a certain level of skill to encrypt, thus we thought about a mechanism that would allow us improving security and uncertainty from employee. That mechanism would read an uploaded image file and encrypt the handwriting and finally convert it into a computer readable value of the type string.  

## Implementation in Camunda
![camunda_handwritten1](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten1.jpg "camunda_handwritten1")

In Camunda the convert process is used once, in the previous steps, the option “prescription” is selected. This will be checked within the if statement prior to the service task. The service task contains two input parameters one is the webhook address to receive the http response and a GET method to receive the http request. The output parameter is a simple JavaScript converting the json object in a variable stored within Camunda. 

![camunda_handwritten2](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten2.jpg "camunda_handwritten2")

## Overview structure of processing chain
![camunda_handwritten3](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten3.jpg "camunda_handwritten3")

### In-depth overview
![camunda_handwritten4](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten4.jpg "camunda_handwritten4")
This webhook allows us to activate the scenario with a http request to Integromat. The corresponding http link given in the webhook must be used in Camunda to get a response. The response depends on the scenario given in Integromat; in our case it triggers the next module. 

![camunda_handwritten5](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten5.jpg "camunda_handwritten5")
Once the webhook is triggered by a http request, it will obtain a certain file on Google Drive and would download the given image of a prescription. In our scenario the Google Drive is connected to a specific user (member of the pharmacy project). 

![camunda_handwritten6](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten6.jpg "camunda_handwritten6")
Our integrated Google Cloud Vision allows us to read the downloaded image of the prescription and transform it into a type string. The string is represented in a json format. The documentation about this library can be accessed through this link: https://cloud.google.com/vision/docs/ handwriting
The library will return any given handwritten char, even line breaks. We were facing several issues with line breaks within a json object; thus, we used a text parser to remove them. 

![camunda_handwritten7](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten7.jpg "camunda_handwritten7")
As already mentioned, the text parser allows us to remove line breaks which are typically coded with (\n) a regular expression within the module allows us to replace these line breaks. The following regex command allows us to perform this modification: (\r\n|\r|\n)

![camunda_handwritten8](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten8.jpg "camunda_handwritten8")
Finally, the response sent back from the http request is a json object containing the converted handwritten prescription. 



Integromat and Google Vision Modules require a subscription, for testing purposes we used the FREE edition, which has certain limitations in operations and data transfer. Prices are listed on https://cloud.google.com/vision#pricing as well as on https://www.integromat.com/org/661054/subscribe. 


![camunda_handwritten10](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten10.jpg "camunda_handwritten10")



# Example
We have here an example of a prescription written by a physician, we would snapshot the part which contains the name of the drug, in this case Estradiol 5mg, now we want to have this converted into a computer readable variable of type String. 


![camunda_handwritten11](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten11.jpeg "camunda_handwritten11")

For this we upload prior starting the process on Google Drive and start the process on Camunda. For the purpose of showing an example, we can simply read the http-request with Postman and receive the following response.

![camunda_handwritten9](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten9.jpg "camunda_handwritten9")
![camunda_handwritten12](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten12.jpg "camunda_handwritten12")
