# Description of the implemented workflow

Handwritten prescription often require a certain level of skill to encrypt, thus we thought about a mechanism that would allow us improving security and uncertainty from employee. That mechanism would read an uploaded image file and encrypt the handwriting and finally convert it into a computer readable value of the type string. 

## Implementation in Camunda
![camunda_handwritten1](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten1.jpg "camunda_handwritten1")

In Camunda the convert process is used once, in the previous steps, the option “prescription” is selected. This will be checked within the if statement prior to the service task. The service task contains two input parameters one is the webhook address to receive the http response and a GET method to receive the http request. The output parameter is a simple JavaScript converting the json object in a variable stored within Camunda. 

![camunda_handwritten2](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten2.jpg "camunda_handwritten2")

## Overview structure of processing chain
![camunda_handwritten3](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten3.jpg "camunda_handwritten3")
![camunda_handwritten4](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Handwritten4.jpg "camunda_handwritten4")

