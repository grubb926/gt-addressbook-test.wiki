## Introduction

The task was to build a small application that can consume a provided AddressBook file and to answer the following questions:

1. How many males are in the address book?
2. Who is the oldest person in the address book?
3. How many days older is Bill than Paul?

## Scope and Approach

I broke down the task into a series of tasks which were as follows:
* Create classes to represent the Address Book and its entries
* Read the provided file, extracting the data
* Convert the data retrieved from the file into an AddressBook object which contained a List of AddressBookEntries (each row of the file)
* Finally create functionality to get the answers to the questions above

Whilst creating the application, I was mindful to approach it as if it were to become a service in its own right, making sure that the code was extensible, fully tested and reusable by potential future needs - for example a REST controller calling the services etc.  

Although there are unit tests that can validate the code, I used test data (a separate file named AddressBookTest), I did however create a CommandLineRunner class called AddressBookRunner that can be ran to answer the set questions using the provided file. 

## Structure

![image](https://user-images.githubusercontent.com/21173288/215425734-47533fb6-5190-4f41-9b65-1bedab47c106.png)

* The data objects can be found under the entity package, they represent the Address Book and its entries
* Services:
  * FileService, with a CSV implementation (CSVFileService) - this is what ultimately reads the file of which the returned data will then be converted into AddressBook objects via the AddressBookService, splitting it out like this allows for easier refactoring if we need to change the file type for instance
  * AddressBookService - as well as generating the AddressBook object(s) from the results of the FileService, it contains the functionality to answer the questions, with the following methods - findOldestPerson, countAmountOfGender, findAgeDifferenceInDays
* AddressBookRunner implements CommandLineRunner and calls the AddressBookService methods to generate the AddressBook from the provided file and the subsequent methods listed above so that we can output the answers to the set questions

## Running the Application

The application has been built using OpenJDK version 19.0.2, if this is an issue, please let me know.

When you have built and ran the application you should see the following in your terminal:

![image](https://user-images.githubusercontent.com/21173288/215434409-07e7a186-9097-4ccd-9e66-9e458f2cf1bd.png)

