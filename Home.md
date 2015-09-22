#  search function 

Currently the search function is a 'custom-command' in the Django project.

It executed here :  /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite

by this commamd : `manage.py search` ( before it needs to download all the project in the repository 'MySQL_test': https://github.com/YannMallegol/HMS2015/tree/master/internship)

and it is located here : /neuro/users/yann.mallegol/Documents/internship/Mysql_test/python_test/mysite/polls/management/commands


More complex queries are possible for example by using : 'fe.query' (line 72 in search.py), we can see all queries executed by the ORM with the print() function but i do not know how to see the result of these queries.

###  Limit of the search function:


It would be more interesting to search in all models not just in Patient model (line 67 in search.py) but it impossible to add attributes which are not in the same table.
















