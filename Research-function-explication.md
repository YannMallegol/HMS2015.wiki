The purpose of the function is to allow users to make query without using the terminal. It could be very interesting to have a research function like Google.

The difficulty is to make a link between different words when the words are not in the same table for example PatientAge and ProtocolName.


Moreover, if the user doesn’t used exactly the same syntax of attributes containing in tables the function has to understand that it is the same word. For example if the user make this query: 

`Protocol:”MPRAGE +DIFFUSION” +Sex:M +Meta:”Neurologically Normal”`

Protocol is ProtcolName in the table and Sex is patientSex. 

After the function has detected keywords, it needed to make a link between each information, if information is linked.

### Suggestion for the future function:



It could be interesting to make a test with Haystack:

http://django-haystack.readthedocs.org/en/v2.4.0/

It is a modular search for Django. It seems to be easily to set up and to use it.



Websites that speak about the research function for Django:

http://julienphalip.com/post/2825034077/adding-search-to-a-django-site-in-a-snap

https://docs.djangoproject.com/en/1.8/ref/models/querysets/#django.db.models.Q

http://www.mabcs.com/category?category=python






