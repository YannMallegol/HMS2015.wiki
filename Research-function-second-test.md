# second test of the search function 

(link to the file https://github.com/YannMallegol/HMS2015/blob/master/internship/Mysql_test/python_test/mysite/polls/management/commands/search.py)

### This test doesn’t work but it could be useful.

It uses the function list() to analyse the query.



This script has made about this type of query :


example 1:  `PatientSex M SeriesDescription DIFFUSION  `

example 2: `PatientAge 007Y `

The script is going to search keywords ( attributes of classes) for example in the first query there are two keywords: 'PatientSex' and 'SeriesDescription'.( it is possible to add a third keyword)

After find keywords the script split the query according to the number of keywords. With the first example the query is divided into two queries:

`first query: PatientSex M`

`Second query: SeriesDescription DIFFUSION`

 After what query is executed separately. The script is going to return two results, one for the first query and another for the second query. 

It is possible to add more information for example:

`PatientSex M 007Y anonymized SeriesDescription DIFFUSION `

`first query: PatientSex M 007Y`

`Second query: SeriesDescription DIFFUSION`



Indeed, even if the attributes doesn't correspond to the information for example 'PatientSex' and '007Y' it is not important because of the keyword is just used to find the table ( for this example it is the patient table and the series table)
After what the script try to find a patient who has these two informations:'M' and 'Patientsex' into the patient table and all series that contain 'DIFFUSION'.

### The biggest problem with this script is that it doesn't make the link between information containing in different tables for example Patient table and Series table.  





