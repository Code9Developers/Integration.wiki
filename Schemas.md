# User
* user id
* user name
* user surname
* user password
* password date
* user contact
* user email
* role
* position
* employment length
* rate
* skill { name, rating, counter }
* current projects { id, skill }
* past projects [ id, skill ]
* events []

# Project
* project id
* project name
* project description
* project start date
* project end date
* owner name
* owner contact
* owner email
* manager id
* employees assigned []
* employee rates []
* project budget
* tasks [] 
* status
* project rating
* milestones []

# Milestones
* milestone id
* description
* end date
* tasks []

# Task
* task id
* task description
* project id
* milestone id
* employees assigned []

# Event
* event id
* description
* event start date
* event end date

# Notification
* notification id
* user id
* message
* date created
* is read (T/F)


