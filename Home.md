Hello, and welcome to Fullbase.

To get started, visit my [Getting Started page](https://github.com/Krillegeddon/Fullbase.dev/wiki/Fullbase,-getting-started)

If you are a great frontend developer, check out if you want to [Get involved?](https://github.com/Krillegeddon/Fullbase.dev/wiki/Get-involved%3F)

If you are interested in licensing or other questions, check out the [Licensing and Q&A](https://github.com/Krillegeddon/Fullbase.dev/wiki/Licensing-Q&A)

## Releases & News:

### 2022-04-??, version 0.2.14.0 (Pending release!!)
* When a field is hidden from user (based on authorization), the value is cleared from backend so that the value doesn't leave the server (in case someone is calling the API directly.
* When a field is read-only (based on authorization), the value is not updated on the backend. This means it's impossible to update a value even if calling the API directly.
* Slight enhancement on authorization mechanism. It is now possible to enter a default behavior and then override this on certain roles. This is a huge benefit when new roles are added to the system, you only need to address the fields that are of interest.
* It is now possible to parameterize properties into a template. E.g. you can create a generic template for an input field with string length validation. You can then parameterize the maximum length, meaning that different fields can use the same template, but with different values for maximum length.
* A template with validation script can also attach C# code with the same type of validation. This is called whenever a form is saved, on the backend. This ensures that invalid data cannot be saved, even if someone is calling the API directly. The same parameterized properties can be used for this C# code also.
* A new mechanism for field- and form-validation. Each field can have a validation-script returning true/false and an error message. The form validation is using each and every field and its status. If the field is invalid, a message is shown to user (I am using standard Bootstrap/invalid-functionality in the example project). If one or more fields are invalid on the form, it is not possible to save.
* Possibility to put fields into separate cards. This is useful if you have a lot of fields on a table, and want to group sets of fields together.
* Tabbed view, make it possible to show only one child card at a time using tabs.
* Possible to edit the built-in search filter, e.g. make it possible to add on custom code for searching a field. Numeric fields are by default possible to search for exact match, more than, less than... but now, you can add on whichever comparison you want.
* Possible to show an overview of all pages and see which roles have access to them. (PROBABLY NEXT RELEASE!)

### 2022-02-23, version 0.2.13.0
* Enhanced templates
* Authorization enhancements (cleaner code is generated to hide/disable fields depending on authorization)
* More flexible handling of filtering numeric values in c#-code. All numeric types are now supported for searching (not only int).

### 2022-02-09, version 0.2.12.0
* New Query Editor. No more hack with textarea. Tables are selected via a very user friendly interface and hierarchy is created based on the relations between tables.
* Visual improvements on DateTime control in generated application
* Better split in the templates for TD-tags, based on datatype.
* Reference manual on Fullbase Developer has been updated.

Demo: https://www.youtube.com/watch?v=ZbaoH31HKVs

### 2022-01-17, version 0.2.11.0
* Possibility to order fields within a container
* Made it possible to search with more variations:
   * Numeric: Exact Match, Less Than and More Than
   * String: Exact Match, Contains and Starts With

Demo: https://youtu.be/W5YU6ltzMyQ


### 2022-01-08, version 0.2.10.0
* Possibility to use custom lookups - lookup data differently in different parts of your application
* Possibility to add custom code in backend code for queries

Demo: https://youtu.be/iVZvEflZ87A

### 2021-12-15, version 0.2.9.0
* Made it possible to import values from a source database that lacks a proper primary key.
* Added more error messages.

### 2021-12-14, version 0.2.7.0
* Made it possible to import enum table values from source database, where no identity-primary key is available.

### 2021-12-12, version 0.2.6.0
* Made importing (from source database) more robust.

### 2021-12-06, .NET 6.0
I just tried upgrading the sample project to .NET 6.0 and Entity Framework 6.0. No code changes needed, it simply worked. I will however not update the templates in the in installation package, if there are people still working with .NET Core 3.1.

### 2021-11-28, version 0.2.3.0
* Possibility to add tables from another database + migrating data.
* Possibility to link custom SQL to adding/removing of columns and tables.

https://www.youtube.com/watch?v=yEjZuwt-bOM

### 2021-11-14, version 0.2.1.0
Minor bug fixes.

### 2021-11-14, version 0.2.0.0
* Added Enum tables. https://www.youtube.com/watch?v=S0nWAWisnkM

### 2021-11-07, version 0.1.0.0
First official release. Please download zip file in this repo and follow the steps in the Getting started-section of this wiki.

If there are any issues, please add Issue here on GitHub, or contact me on christian@fullbase.dev.

