## DB Fields
* id 
* name
* surname
* password
* password_date
* profile_pic
* email
* role 
* employee_length
* skills []
* current_projects []
* past_projects []

## Inputs that should be on the admin page

* id (For entering the employee id, Maybe need to put some validation depending on how the employee_id is structured)
* name 
* surname
* password (employee will be able to change password on profile page)
* confirm_password
* email
* role (maybe a drop down but the input can only be **employee,manager,admin**)
* skills (multiple skills)
* past_projects (projects that the employee was assigned to before this system was created, should allow for multiple inputs)