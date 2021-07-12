## Getting Started

- Clone the repository from Github  
    ```git clone https://github.com/redcanaryco/surveyor.git```
- Change to the surveyor directory  
     ```cd surveyor```  
- Run setup.py to install all the required dependencies  
  ```python setup.py``` 

### Updating Existing Local Git Repos

- We strongly recommend updating any existing local clones to point to the new repository URL. You can do this by using git remote on the command line:
```git remote set-url origin https://github.com/redcanaryco/surveyor```

## Requirements
In order to use Surveyor, you will need access to API tokens for the respective EDR platforms you are using. To find more in depth information about API credentials please visit the respective EDR pages. 
- [VMware Carbon Black EDR]()
- [VMware Carbon Black Enterprise EDR]()
- [Microsoft Defender for Endpoint]()

 



## Using

### Definition Files
There are over a dozen predefined definition files that can be run out of the box against an environment. Definition files allow you to query an environment for a group of processes and/or hashes at a single time.  
To run Surveyor using a predefined definition file, you’ll want to use the following command:  
    ```./surveyor.py --deffile [DEFINITION FILE LOCATION]```  
    Example: ```./surveyor.py --deffile definitions/file-transfer.json```  

### Definition Directory
Using the ```--defdir``` option, you can run Surveyor against an entire directory of definitions at once.  
    ```./surveyor.py --defdir definitions```

### Output Location
The default output file is located in the directory Surveyor is run and titled - survey.csv. You can use the ```--output``` option to specify a different location and name for surveyor output.  

### EDR
By default surveyor will attempt to use Carbon Black Response to to run it's queries.   
- If you would like to use it against a VMWare Enterprise EDR environment you must use the ```--threathunter``` option.  
```./surveyor.py --threathunter --defdir definitions```
- If you would like to use it against a Microsoft Defender for Endpoint environment you must use both the ```--atp``` option as well as provide the location of the credential file with the ```--creds``` option. 

### Query 
If there is no current definition file or you want to search for something specific, you can use the ```--query``` option to provide a query. The query should mimic the same syntax that would be used in the GUI query.  
   ```./surveyor.py --query 'process_name:explorer.exe AND username:joebob'```

### Profile
To differentiate between different Carbon Black profiles add the ```--profile``` tag to the command line.  
```./surveyor.py --profile``` 

