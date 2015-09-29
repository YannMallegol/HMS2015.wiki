# second test of the search function

This test doesn’t work but it could be useful.

It uses the function list() to analyse the query.



This script has made about this type of query :


example 1:  `PatientSex M SeriesDescription DIFFUSION  `

example 2: `PatientAge 007Y `

The script is going to search keywords ( attributes of classes) for example in the first query there are two keywords: 'PatientSex' and 'SeriesDescription'.( it is possible to add a third keyword)

After find keywords the script split the query according to the number of keywords. With the first example the query is divided into two queries:

first query: PatientSex M
Second query: SeriesDescription DIFFUSION

After what query is executed separately.

