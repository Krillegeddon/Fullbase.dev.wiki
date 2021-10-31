# Fullbase – Get Started
## Database
### Add Table Groups
If you want, you can use table groups to group tables together. To create a new table group, click the + sign on the top of this panel.
### Add Table
To create a new table, click the table button [T] on the table group where you want your new table to be.

### Add Field
To create a new field, click the F-button on the table.
Type the name of the field ("UserName" in this example) and also type. If type is "string", you also need to specify the length (100 in this example)

### Add Foreign Key / Parent relation
To create a foreign key to a parent table, click the R-button on the table. Enter the object name of the parent. By default, this name is the same as the table name. "Department" in this example

In this example, we have just added a foreign key to the Person table to Department table. I.e. each person will belong to one Department.
Fullbase will now generate the SQL for the table and the resulting table looks like this:

There will also be class for Entity Framework for Person table:

And Department table:

As you can see, on the Department table, there is a list of Persons.
There are scenarios where the table name cannot be the same as the object name (in first example the Object/Property name was Department, and the table is named that also. In case you want to override this, you click the settings icon on the reference:

A modal is now shown:

In this case, on the Person table, we want to use a recursive relation. Each Person will have a Manager, which is a foreign key back to Person.
There will be a column on Person table named ManagerID, it will point to table Person. On the parent table (in this case the same), there will be a list of Persons, and that list will be named Employees instead of Persons:

Augmented Views
There are scenarios where you need to add fields in a select statement that requires some traditional SQL hacking. For instance when you need to count occurances or do some other lookup or logic. For this, Fullbase has something called Augmented Views.
An Augmented View is always connected to a table. In order to create a new Augmented View, just click the V-icon on the Table:

Type the name of the Augmented View and then add the columns, by clicking the C-button on the Augmented View:

In this example there are two columns, one named TempNum and the other Quadruple. In order to type the SQL, just hit the Edit SQL-button:

The view must first include the primary key and then a matching field for each specified field. In future versions, Fullbase will automatically generate fields based on SQL.

Controllers
A controller will result in code for CRUD operations to all involved tables. Svelte components are created for:
Filter – this is where your user can enter search criteria and click the "Search button".
Search – this is the grid where your user will see the search results. Your user can click a row which then loads the details.
Details – one item is shown in the details view and your user can edit and also save.
When creating a controller, you hover the table you want to create it for and click either LU or E button (Lookup or Extended, see below). If you want to create a specific controller, you can just click LU and then rename the controller to a more specific name.
In this example, we create a Lookup Controller for table Project. There are three columns where queries are entered

In the filter column, you shall include tables that will be populating drop-downs. In the example above, the user will be able to search all Projects for a specific ProjectType. Since this is a small table, we probably want to display that in a drop-down. In order for Fullbase to draw a drop-down, all ProjectTypes must be read – hence, include ProjectType table under Filter-column.
To add a query, click the green + above.
In the Search-column, you specify the root table in the top and then all parent tables that is to be included in the filter and also search-grid. In this example, we want to be able to search for ProjectType also. All fields in the included tables are availble to search for:

And you can specify exactly how to style the panel (more on that later in the Templates section).
When user hits Search, the search grid is shown. All colums from all tables are shown:
In the Templates section, it is described how to hide certain columns and also how to change titles and styling.
The Details panel is also generated based on the query. Every field can be edited by default and all fields are shown. This is also described more in the Templates-section.

In the Details query, it is important that all Parent tables are included. In this case, Project only has one parent table (ProjectType).
When editing the Project, perhaps you want to show ProjectType as a drop-down. In the same manner as for the Filter-section, you need to add a new query (the right +-sign) and include the table name.
Lookup Controllers
A good strategy would be to have a Lookup Controller for each table, except many-to-many tables.
A Lookup Controller is used in your final application when your users are looking up data, e.g. If your GUI wants your user to specify a user, and there are many users in the systems (more than can fit into a drop-down), then your user can either use Quick Search or Advanced Search to find the wanted user. This is when the Lookup Controller comes into play.
Also, if you create a very simple Lookup Controller for an administrative function (e.g. Managing Departments or Roles), the resulting code can be used for CRUD in your final application too.
Extended Controllers
In the case you use Grid layout, i.e you want to show items in a table, like this:

Then, when your user clicks the Add button or clicks a row (= Edit row), then your user is getting redirected to a more detailed view, where the row can be edited within a modal, like this:


In this case, you create an Extended Controller of Project_Person_Role, that will handle the details for one row. It's very important that you include all parent tables.
Child tables
In the example project (Empty Project) which is included in the installation package of Fullbase, you can check out the controller named "Project".

It is built in the same way as ProjectLookup, but has some more data in it. First of all, the search grid includes the data from the Augmented View. The Details also includes child tables. Project_Person_Role is a many-to-many that connects Project to Person and also stores which Role this person has in the project.
So the query indicates that under Project we want all Project_Person_Roles (not the last s, it is the name of the Entity Framework list name) on the Project-object. For each of these, we need to fetch all parent tables (Person and Role) and for each of those, we can include more parent tables if we want to show these values. Note that the third parent table (Project) is not included here. It is not needed since Project is implied to be the one from the level above.
The GUI that is created will have the possibility to add a new Project_Person_Role object under the Project. The ProjectID will be pre-populated but your user must pick one Person and one Role. Looking in the queries below, we have Role included, which means your user will select this via a drop-down. The Person however is not included, so your user will need to use Quick Search or Advanced Search to select the person.

Details
When saving your project, Fullbase keeps track of all fields that are included in your application. You can view all of them in the Controller view, expand the DETAILS section:

The fields are shown as cyan colored items. Each field has a global path, e.g. Project.ProjectName. That is simply the path, within this controller, where the field is located. The purple items are containers. By clicking these, you will get to edit how the fields are being shown.
We can click Project.ProjectName, and then the details editor is shown:

The text box is a default title. So everywhere in your application when you show the ProjectName of table Project, this should be presented as "Project Name":

The check-boxes will control where to show the field. If you want your user to be able so search for this, you check "Inlucde in Filter".
If you want the value to be included in the search grid, you check "Include in Search results".
If you want the user to see and edit this value in Details section – you check "Include in Details".
The last checkbox "Include in QuickSearch" is only applicable for Lookup Controllers (in coming versions of Fullbase, this checkbox will be hidden when not applicable). If you want this column to be part of the free text search, you check "Include in QuickSearch".
Hide sections
It is possible to hide entire sections, by just clicking "Hide" checkbox next to the container name. E.g. The Project.ProjectType-container. If you include this container, it will actually become possible to first select a ProjectType to the Project, and then edit the ProjectType, e.g changing the name of the ProjectType:

As shown here, the project type "By hour", the project type name is "By hour CHANGE!!". It is not always that users should have this freedom, so in these cases, just hit "Hide" checkbox next to the container and this info gets hidden.
The users will now only be able to select which Project Type to use for the Project – but not changing the ProjectType itself.
Templates
After following the steps previously, you have a pretty good working prototype of your application. From now on, everything is about making your application look exactly how you want!
Fullbase uses a Template system. The templates that are shipped with Fullbase are always visible in the GUI, so that you can show the "Factory reset" template. Templates can be quite finicky, but a tip is to compare the template and the resulting Svelte-file that is generated. It can be mentioned that I have plans to include an "AI" in future releases of Fullase, where you can simply edit the Svelte/Typescript directly, and Fullbase will understand what to update in the Template.
Also, the Template concept only applies to Svelte/Typescript today. It will soon be possible to manipulate the Templates for backend code in later versions too.
Checking the Details for Project.ProjectName:
This field is shown in Filter, Search and Details. The templates (cyan colors) are possible to edit. If we hide this field from e.g. Filter, the templates for Filter will no longer be applicable:

Let's check out the Search templates, we have one for SearchTh and one SearchTd. The Th is the header section and Td is each row.
There are three ways of changing the markup. Either you change the Default-template. This will impact all fields in your entire application. You can do a "One-off", which is that you do one specific layout for this particular field only – it doesn't affect anything else. The third option is that you create a Template theme. You can name that theme and re-use it on other fields throughout your application.
If you need to check the built-in template, you can click "Factory reset" and the shipped Fullbase Template is shown.
Let's do a One-off, and add a yellow color to the header:
Searching in the application will render this header in yellow instead:

Doing similar change on the Td:
And the blue color is shown in the search grid:
Clicking on e.g. The root element, Project, a lot of different templates are shown:
There are about five templates per section. Every single character in the final Svelte/Typescript file has been generated from these Templates. It is possible to add on your own Typescript code, add your own CSS or change markup for everything.

Authorization
All authentication and authorization is done by your own application based on your corporations policies. However, Fullbase will assist in implementing your accesses. In order to utlize this option, you can click the settings icon next to the Save button in the top left corner. That will take you to the Settings modal.
Today, the only things that can be edited is the roles. You can add roles, change their names and delete via this option.
The roles that you specify here are reflected in following typescript class on client:
This class should not be changed.
In your application, you create your own UserAuthentication class that inherits the automatically generated:
In this class, you can store any type of information that you want.
These two classes are also generated on the backend side of the application. On the backend side, your authentication and authorization is performed. For each user that logs in, you must set the role booleans. When this is done, your user has been both authenticated and authorized by your proprietary code, and you can now use Fullbase functionality to hide/show/readonly every piece of information.
First level is on controller side. You can specify who can see the page and in which level:
Also, for each field, you can click the AUTHORITIES tab:
So for instance, let's say that Default role cannot edit this field and Guest cannot even see it:
And I simulate being part of the Default role:

It can be mentioned that in the EmptyProject project, I have made it possible to change your user's authorization by ticking/un-ticking checkboxes.
Project Name is now read-only.
Let's try to change my role to Guest:
Project Name is hidden,. The layout of this can be modified.
