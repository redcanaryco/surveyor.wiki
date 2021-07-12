## VMware Carbon Black EDR (formerly known as Carbon Black Response)

Surveyor utilizes the Carbon Black API to run it’s queries against the endpoints in your environment.

You can find in-depth instructions on how to create and populate your Carbon Black API (cbapi) credentials in the cbapi repo found here: https://github.com/carbonblack/cbapi-python

Once you have the API token, you should be able to follow these step-by-step instructions:

* Grab your API token located in your user profile in your Carbon Black portal. 
* Your API token should be stored in one of the following default credential file locations:  
  - /etc/carbonblack/
  - ~/.carbonblack/
  - /current_working_directory/.carbonblack/

Utilize the following naming conventions for your credential files ```credentials.response```.

Unless otherwise specified with the ```--profile``` tag, the credentials and URL provided in the ```[default]``` configuration will be used.  
```./surveyor.py --profile otheruser --defdir definitions```