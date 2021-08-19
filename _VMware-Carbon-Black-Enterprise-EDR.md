## VMware Carbon Black Enterprise EDR 

In order for Surveyor to work with VMware Carbon Black Enterprise EDR an api key is required. 

You can find in-depth instructions on how to create and populate your Carbon Black API (cbapi) credentials in the cbapi repo found here: https://github.com/carbonblack/cbapi-python


* Create a credentials.psc file located in one of the following locations
  - /etc/carbonblack/
  - ~/.carbonblack/
  - /current_working_directory/.carbonblack/


For ThreatHunter, we have found that the following API permissions work best and return the appropriate results from Surveyor.

- Create, update, and delete custom watchlists and related reports and IOCs - Read
- Custom Detections - Feeds - Create,Read,Update,Delete
- Access and manage configuration settings to forward events - Read
- Access event and process data; create and cancel searches - Create,Read,Update,Delete
- Retrieve SHA-256 hash metadata of stored binaries - Read
- Unified Binary Store - File - Read 

Unless otherwise specified with the ```--profile``` tag, the credentials and URL provided in the ```[default]``` configuration will be used.  
```./surveyor.py --profile otheruser --defdir definitions```
