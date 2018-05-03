[Return to Create DB Solution](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Create-NuGet-DB-Solution)
# Script Database Objects

**Import Database Objects into a Visual Studio database**

## Schema Compare

* Right--click on the DB project then on **Schema Compare...**

    **Do not use Import:** this will import all objects from the dependencies. **Schema Compare** scripts objects that are not in any of the dependencies.
![Schema Compare](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbSchemaCompare.PNG)
* Exchange the source and target

![Exchange source and target](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbExchangeSourceTarget.PNG)

* Click on the Select source dropdown, then on **Select source...**

![Select source...](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbSelectSource.png)

* Click on **Select Connection...**

![Select Connection...](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbSelectConnection.png)

* Click on the connection if it is listed, otherwise on **Browse**:

![Browse Connection](https://github.com/JamieO53/nuget-for-sql-projects/tree/master/Wiki/Images/ScriptDbBrowseConnection.png)

* Fill in the server and database deployed or created earlier, and **Connect**

* Click on **OK**

* Click on **Compare**

![Click on Compare](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbClickCompare.png)

* Confirm the selection

![Click on Compare](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbConfirmSelection.png)

* Click on **Update** to create the SQL scripts

![Click on Compare](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/ScriptDbUpdate.png)



