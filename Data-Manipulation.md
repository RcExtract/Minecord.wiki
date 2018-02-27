Minecord stores data within database. This tutorial teaches you how to load and save data with commands, how to use DatabaseManager, and how to modify data directly in database.
# Commands
- `/minecord reload`: Reloads properties and data.
- `/minecord reload config`: Reloads properties.
- `/minecord reload database`: Reloads data.
# Database Manager Manual
Take a look at the DatabaseManager source code at [here](https://github.com/RcExtract/Minecord/blob/master/src/main/java/com/rcextract/minecord/DatabaseManager.java).
The `initialize()` method updates DatabaseManager paramaters by taking a look at the existing databases and tables, to tell it whether it should call the `loadData()` method or `loadDataFromOld()` method on data load. (Commands currently does not support `loadDataFromOld()`) This method also generates databases and tables if not existing. You are recommended to always do the `initialize()` method before loading or saving data, or you have modified the data directly in database.