People who use iSense fall into one of three categories:

1. Stand alone users (e.g. Jim, entering his hiking data)
2. Teachers, who set up activities for students and analyze their data
3. Students who don't have the time or resources to make individual user accounts.

In order to support these three categories of users, we will split the current concept of "user" in iSense into two things:

##  User Accounts

These act like accounts currently do on iSense.

In addition, User Accounts can create Class Accounts. A User Account has full administrative control over Class Accounts that it creates and over any data created by those accounts.

## Class Accounts

A Class Account is intended to be used by a class of students to enter data into projects owned by the User Account that created it. It can't do anything else. It has its own username and password for logging in to iSense.

Since a class account represents multiple human beans, the data entry UI should prompt for the name of the contributing student. Since we know whether data is being entered from a class account or a user account, we don't need to prompt for name when data is being entered from a user account.