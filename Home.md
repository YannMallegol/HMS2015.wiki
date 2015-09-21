# ### ######## search function #########

Currently the search function is a 'custom-command' in the Django project.

It executed here :  /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite

by this commamd : `manage.py search`

and it is located here : /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite/polls/management/commands


More complex queries are possible for example by using : "fe.query" (line 72 in search.py), we can see all queries executed by the ORM with the print() function but i do not know how to see the result of these queries.

###  Limit of the search function:


It would be more interesting to search in all models not just in Patient model (line 67 in search.py) but it impossible to add attributes which are not in the same table, example : 

`qry = get_query(' 007M  114326  M', ['PatientID','PatientName','PatientSex','PatientAge', 'PatientBirthDate', 'PatientBirthTime','StudyDescription','StationName',
        'ManufacturerModelName','StudyInstanceUID','Pathology','StudyDate','StudyTime','AccessionNumber','InstitutionName','ReferringPhysicianName','PerformingPhysicianName',
        'ModalitiesInStudy', 'MagneticFieldStrength'

        ])`


This command is wrong because of it's a mix between two tables, Patient en Study












