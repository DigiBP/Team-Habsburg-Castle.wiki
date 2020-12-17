## Process Analytics 

Now that the pharmacy process has been digitalized, we’d like to get additional inputs regarding the possible outlook. Fortunately, during our development log data has been created which we can access and analyze to get a deeper insight.
As we’ve learned within our Moodle course, we downloaded the needed data as a JSON-file, converted it into [csv](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/logs/logs_cleaned.csv)-format 
and started modifying it accordingly. The result was a cleaned CSV-file prepared to import into the chosen analytics tool. 

### Import into Disco App

For our analysis, we chose “Disco”, because of the free educational license we had access to. Due to our previous formatting work, the assignment settings of our needed columns and the following import could be performed successfully.

![DiscoApp](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Analytics_01.PNG "DiscoApp")

### Map

As we can see, the tool has been able to reproduce our process map. Although the map shows up in a different style than our Camunda model, the process flow looks almost identical.

![Tree](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Analytics_02.PNG "Tree")

A point which was a bit surprising to us, was the direct connection within the log data from the tasks “Asses order” to “Calculate AMBV risk value”, as the decision on the manufacturability should be usually a prerequisite. 
Also, the visualized connections from the process step “Provide AMBV details” to the next possible sequence flows could be used as possible input for improvement. In this case, the cause is probably triggered because of the deposited service-task, which has been willingly designed for the usage of both methods POST and GET.

![highlighted](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Analytics_03.PNG "highlighted")

### Statistics

Through the statistics option, the usage and performance of our activities could be analyzed. We see, that on average the human tasks are still the most time-consuming ones. But on the other hand, we see a recognizable difference within the duration of the two tasks for generating the pharmacy or clean lab protocol. Now the investigation could be started, if the reason for this difference lies on the predecessor service task both have or not.

![statistics](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Analytics_04.PNG "statistics")

What we could also take as a future indicator are the statistics regarding our activity types. Currently, the frequency of the user tasks lies by 41.33%. For future development, a possible target might be to decrease this percentage number to get an even higher degree of automation. 

![percentage](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Analytics_05.PNG "percentage")
