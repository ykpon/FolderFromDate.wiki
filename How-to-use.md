Create .reg file and put this content:    
> Windows Registry Editor Version 5.00
> 
> [HKEY_CLASSES_ROOT\Directory\Background\shell\Create folder from date\command]
> @="H:\\Programs\\FolderFromDate\\FolderFromDate.exe"  
**H:\Programs\FolderFromDate\FolderFromDate.exe** - path to compiled file.
Run file and use this context element on any folder:     
![example](https://i.imgur.com/OdD9lW5.png)