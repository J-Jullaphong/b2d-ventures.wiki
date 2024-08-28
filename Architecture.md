# Architecture
![Django Architecture](https://github.com/user-attachments/assets/c25acce1-eafb-476c-bdf5-d1033438b175)

Django uses this Model-View-Template (MVT) pattern to process user requests and return responses, keeping the application organized and efficient.

`User` : Interacts with the web application. <br>
`URL` : Maps user requests to specific views. <br>
`View` : Handles logic, interacts with models, and passes data to templates. <br>
`Model` : Manages the data and database interactions. <br>
`Template` : Renders HTML based on data from the view. <br>
