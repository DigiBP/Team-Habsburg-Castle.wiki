## Background

For our pharmacy process model, our group defined two separate process roles which are also split into two separate lanes.
We planned to assign certain authorizations for these roles regarding the available human tasks and the access management within the application.
Unfortunately, the behavior of the authorization’s management within the “Camunda Admin” didn’t behave as defined, we received a feedback from the course management, that this is a known, but unfortunately as yet unresolved issue, within the Camunda cloud application. The caused problem goes probably back to the reason, that within the cloud version the defined authorizations within the admin menu are being synchronized just after the login-procedure and not before/during. Because of this reason we’re only able to show within this article our steps as a prepared solution once this issue is solved.

## Define User groups
For our process, we defined a total of three user roles according to the real-world scenario and created therefore the needed groups where the users have been assigned to:

![groups](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Roles_01.PNG "groups")

So, based on our preparation the needed user accounts and groups have been created within the application. After reviewing every account's correctness, they have been assigned to the suitable group.

![list](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Roles_02.PNG "list")

With the help of these groups, we wanted also to manage the access to certain process tasks, for example, a pharmacist activity could be only claimed by a pharmacist role and not an assistant. Because of the error caused by Camunda we were not allowed to define this kind of expression as otherwise, an error message would be the result during our testing, although we were assured that our approach has been correct.

![Camunda](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Roles_03.PNG "camunda")

For managing the application authorizations we also assigned the appropriate permissions per group according to our considerations. Unfortunately, here also the Camunda error prevents a completely verifiable result, as after several testing and the correct modifications the behavior of the users permissions are not as they should be per definition.

![authorization](https://raw.githubusercontent.com/DigiBP/Team-Habsburg-Castle/master/src/common/images/Roles_04.PNG "authorization")

## Outlook
An outlook to solve this problem might be to define Java-classes which override the application's default settings and replace them with pre-defined ones. Although a certain level of Java programming knowledge is required to fulfill this task.
