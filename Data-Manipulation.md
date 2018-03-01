Minecord stores data within database. This tutorial teaches you how to load and save data with commands, how to use DatabaseManager, and how to modify data directly in database.
# Commands
- `/minecord reload`: Reloads properties and data.
- `/minecord reload config`: Reloads properties.
- `/minecord reload database`: Reloads data.
# Database Manager Manual
Take a look at the DatabaseManager source code at [here](https://github.com/RcExtract/Minecord/blob/master/src/main/java/com/rcextract/minecord/DatabaseManager.java).
The `initialize()` method updates DatabaseManager paramaters by taking a look at the existing databases and tables, to tell it whether it should call the `loadData()` method or `loadDataFromOld()` method on data load. (Commands currently does not support `loadDataFromOld()`) This method also generates databases and tables if not existing. You are recommended to always do the `initialize()` method before loading or saving data, or you have modified the data directly in database.

The `loadData()` method loads data to the InternalManager assuming that the minecord database is using the latest saving format. If the saving format is outdated, you must call `loadDataFromOld()` instead, otherwise **errors will occur and your data will be corrupted.**

The `loadDataFromOld()` method loads data to the InternalManager assuming that the minecord database is using the previous saving format. If the saving format is more outdated, you may want to manipulate the data manually to make it support for loading. If the saving format is up to date, you must call `loadData()`. **Any violation of the rules above will occur errors and corrupt your data.**
# Manipulation via Database
You are recommended to edit data through Minecord, because an API and commands will be provided to simplify your manipulation towards data. Alternatively, you can edit data directly through dataabase. This section teaches you how to read and edit data via database properly. _This tutorial only teaches you how to manipulate data via MySQL when the data saving format version is 6.0._
## Version
Starting from version Beta 11.0, database storing the data now is named along with the saving format version, starting from 5.1.
## Name
The database is named "minecord{VERSION}" with dots replaced with "dot", for example "minecord6dot0" (Case sensitive).
## Tables
There are several tables storing different type of data, including "server", "channel", "user", "identities", and "listeners". (Changing soon as Minecord 1.1.0 releases).