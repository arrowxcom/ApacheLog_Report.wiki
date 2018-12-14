To Parse the data from the Apache log server you will need to use the following github link and run the Powershell command associated with it:

 https://gist.github.com/sunnyone/4291248

A sample of the Powershell command is:
Read-ApacheLog -Path C:\Folder\ApacheLog.log | Export-Csv C:\Folder\CSVOuputFile.csv

Once the data is output as a CSV, open with Excel, delete row 1 (the headers are currently in row 2 and need to be row 1).  Your data is ready to import over the Access Database.