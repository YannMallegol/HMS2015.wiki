#  research function 

Currently the search function is a 'custom-command' in the Django project.

It executed here :  /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite

by this commamd : `manage.py search` ( before it needs to download all the project in the repository 'MySQL_test': https://github.com/YannMallegol/HMS2015/tree/master/internship)

and it is located here : /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite/polls/management/commands

example of research : 

`qry1 = get_query(' 007M    M', ['PatientID','PatientName','PatientSex','PatientAge', 'PatientBirthDate', 'PatientBirthTime'])`

result: `[<Patient: 4414712>, <Patient: 4448220>]`






More complex queries are possible for example by using : 'fe.query' (line 72 in search.py), we can see all queries executed by the ORM with the print() function but i do not know how to see the result of these queries.

###  Limit of the search function:

 If we search information about two different tables the result is null.

Example: with '114326' a information about the series

`qry1 = get_query(' 007M   114326 M', ['PatientID','PatientName','PatientSex','PatientAge', 'PatientBirthDate', 'PatientBirthTime'])`


Result: `[]`

It would be more interesting to search in all models not just in Patient model (line 67 in search.py) but it impossible to add attributes which are not in the same table.

for example :

``qry1 = get_query(' 007M   114326 M', ['PatientID','PatientName','PatientSex','PatientAge', 'PatientBirthDate', 'PatientBirthTime','StationName','ManufacturerModelName','StudyInstanceUID'])`
`

















