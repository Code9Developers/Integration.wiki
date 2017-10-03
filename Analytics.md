# how long each manager worked with employee (only for past projects):
* for each past project:
* get manager from single project
* get project duration
* get all employees from project and their duration worked on project

### Output example
[
 { manager_name:"manager1",
   [{name:"employee1",hours_worked:34},{name:"employee2",hours_worked:55},...]
 },
 { manager_name:"manager2",
   [{name:"employee1",hours_worked:56},{name:"employee2",hours_worked:5},...]
 }
]

### How it's implemented:
[
 { manager_id:"manager1", employees_worked_with: 
   [{employee_id:"employee1",hours_worked:34},{employee_id:"employee2",hours_worked:55},...]
 },
 { manager_id:"manager2", employee_worked_with: 
   [{employee_id:"employee1",hours_worked:56},{employee_id:"employee2",hours_worked:5},...]
 }
]
