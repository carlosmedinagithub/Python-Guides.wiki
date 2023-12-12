# Step (1)
Create your module_name.py file with the necessary classes.

Lets say that GmailService.py has a GmailService defined inside of it

And GmailService.py is in a folder called service

and service is in a folder called emails.

You must create an empty file called __init__.py inside the service folder and the emails folder

Their presence tells Python to treat these directories as Python packages, which allows you to use the from package import module syntax.

```python
# And this is how you import the GmailService class in python
from emails.service.GmailService import GmailService
```

