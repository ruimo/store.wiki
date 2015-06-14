# Users

There are three types of users.

* Super user
    Super user can do anything including administration tasks and purchasing.

* Store owner
    Store owner can do some sort of administration tasks tasks and purchasing.

* Buyer
    Buer can only do purchasing.

## Users and database

The main table storing users is store_user table (you can see [ER diagram](https://www.ruimo.com/jenkins/view/store/job/store-erd-snapshot/doclinks/1/relationships.html)). Store owner has a record in site_user table. The following table shows three types of users and database record.

| User type   | store_user record | site_user record |
|-------------|-------------------|------------------|
| Super User  | user_role=0       | none             |
| Store Owner | user_role=1       | yes              |
| Buyer       | user_role=1       | none             |

## Employees

The application supports employee users. Sites for employees not for everyone. In this case, the user id of employee should be in format "n-xxxxxx" where n is site id (surrogate key of site table).