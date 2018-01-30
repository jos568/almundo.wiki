# SPRING BOOT WITH QUARTZ USING MYSQL DATABASE
In order to make an asynchronius work with incoming calls, i decided to use a quartz job as manager for incoming calls.

* [MODELS](https://github.com/jos568/almundo/wiki/MODELS)
* [CLASSES](https://github.com/jos568/almundo/wiki/CLASSES)
* [TECHNOLOGIES](https://github.com/jos568/almundo/wiki/TECHNOLOGIES)

## ABOUT CALLS MANAGEMENT
In first time the application assign to all employees all posible unassigned calls, if no employees are free, the application shows a logger message that informs the call is not processed, all has the capability to inform if the call is a callback call, with a logger message please wait until our call, also both messagee can be improve with a better message system to send that messages to user in asynch way.

## DISABLE QUARTZ FOR TEST
For test popoueses you can disable QUARTZ JOB, by changee the propertie quartz.enabled to false, also you can change de frequency of job using the property samplejob.frequency to any number in miliseconds. both properties are in aplication.properties file, in resources directory

## ENABLE SQL STATEMENTS IN CONSOLE
In the application.properties file, locate in resource directory you can find the property spring.jpa.show-sql, you must this propertie to true in order to see sql statements.

## SQL DATA FOR TEST
In the roor of the git you find a folder called Scripts in this folder you have two scripts to make a basic test of the application in MYSQL