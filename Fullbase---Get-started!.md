<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.1.9  (Win32)">
	<META NAME="CREATED" CONTENT="20090416;11320264">
	<META NAME="CHANGEDBY" CONTENT="Christian Jansson">
	<META NAME="CHANGED" CONTENT="20211031;23450461">
	<META NAME="Info 1" CONTENT="">
	<META NAME="Info 2" CONTENT="">
	<META NAME="Info 3" CONTENT="">
	<META NAME="Info 4" CONTENT="">
	<STYLE TYPE="text/css">
	<!--
		@page { margin: 2cm }
		P { margin-bottom: 0.21cm; so-language: zxx }
		H1 { margin-bottom: 0.21cm }
		H1.western { font-family: "Arial", sans-serif; font-size: 16pt; so-language: zxx }
		H1.cjk { font-family: "Andale Sans UI"; font-size: 16pt; so-language: zxx }
		H1.ctl { font-family: "Tahoma"; font-size: 16pt; so-language: zxx }
		H2 { margin-bottom: 0.21cm }
		H2.western { font-family: "Arial", sans-serif; font-size: 14pt; so-language: zxx; font-style: italic }
		H2.cjk { font-family: "Andale Sans UI"; font-size: 14pt; so-language: zxx; font-style: italic }
		H2.ctl { font-size: 14pt; so-language: zxx; font-style: italic }
		H3 { margin-bottom: 0.21cm }
		H3.western { font-family: "Arial", sans-serif; so-language: zxx }
		H3.cjk { font-family: "Andale Sans UI"; so-language: zxx }
		H3.ctl { so-language: zxx }
	-->
	</STYLE>
</HEAD>
<BODY LANG="de-DE" DIR="LTR">
<H1 LANG="zxx" CLASS="western">Fullbase &ndash; Get Started</H1>
<H2 LANG="zxx" CLASS="western">Database</H2>
<H3 LANG="zxx" CLASS="western">Add Table Groups</H3>
<P LANG="zxx">If you want, you can use table groups to group tables
together. To create a new table group, click the + sign on the top of
this panel.</P>
<H3 LANG="zxx" CLASS="western"><IMG SRC="Fullbase%20reference_html_m55665fce.gif" NAME="grafik3" ALIGN=LEFT WIDTH=94 HEIGHT=24 BORDER=0><BR CLEAR=LEFT>Add
Table</H3>
<P LANG="zxx">To create a new table, click the table button [T] on
the table group where you want your new table to be.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m930b418.gif" NAME="grafik2" ALIGN=LEFT WIDTH=147 HEIGHT=30 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<H3 LANG="zxx" CLASS="western">Add Field</H3>
<P LANG="zxx">To create a new field, click the F-button on the table.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m20afe04c.gif" NAME="grafik4" ALIGN=LEFT WIDTH=218 HEIGHT=26 BORDER=0><BR CLEAR=LEFT>Type
the name of the field (&quot;UserName&quot; in this example) and also
type. If type is &quot;string&quot;, you also need to specify the
length (100 in this example)</P>
<H3 LANG="zxx" CLASS="western"><IMG SRC="Fullbase%20reference_html_5420a060.gif" NAME="grafik11" ALIGN=LEFT WIDTH=175 HEIGHT=40 BORDER=0><BR CLEAR=LEFT></H3>
<H3 LANG="zxx" CLASS="western">Add Foreign Key / Parent relation</H3>
<P LANG="zxx">To create a foreign key to a parent table, click the
R-button on the table. Enter the object name of the parent. By
default, this name is the same as the table name. &quot;Department&quot;
in this example</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_43a5976f.gif" NAME="grafik5" ALIGN=LEFT WIDTH=185 HEIGHT=79 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In this example, we have just added a foreign key to
the Person table to Department table. I.e. each person will belong to
one Department.</P>
<P LANG="zxx">Fullbase will now generate the SQL for the table and
the resulting table looks like this:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_33d8f92.gif" NAME="grafik7" ALIGN=LEFT WIDTH=275 HEIGHT=230 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">There will also be class for Entity Framework for
Person table:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m21136129.gif" NAME="grafik6" ALIGN=LEFT WIDTH=642 HEIGHT=172 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">And Department table:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_2621a36d.gif" NAME="grafik8" ALIGN=LEFT WIDTH=430 HEIGHT=181 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">As you can see, on the Department table, there is a
list of Persons.</P>
<P LANG="zxx">There are scenarios where the table name cannot be the
same as the object name (in first example the Object/Property name
was Department, and the table is named that also. In case you want to
override this, you click the settings icon on the reference:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m2a502a17.gif" NAME="grafik9" ALIGN=LEFT WIDTH=109 HEIGHT=25 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">A modal is now shown:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_3ea79cc7.gif" NAME="grafik10" ALIGN=LEFT WIDTH=504 HEIGHT=237 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In this case, on the Person table, we want to use a
recursive relation. Each Person will have a Manager, which is a
foreign key back to Person.</P>
<P LANG="zxx">There will be a column on Person table named ManagerID,
it will point to table Person. On the parent table (in this case the
same), there will be a list of Persons, and that list will be named
Employees instead of Persons:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m66606549.gif" NAME="grafik1" ALIGN=LEFT WIDTH=456 HEIGHT=71 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<H3 LANG="zxx" CLASS="western">Augmented Views</H3>
<P LANG="zxx">There are scenarios where you need to add fields in a
select statement that requires some traditional SQL hacking. For
instance when you need to count occurances or do some other lookup or
logic. For this, Fullbase has something called Augmented Views.</P>
<P LANG="zxx">An Augmented View is always connected to a table. In
order to create a new Augmented View, just click the V-icon on the
Table:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m20afe04c.gif" NAME="grafik12" ALIGN=LEFT WIDTH=218 HEIGHT=26 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">Type the name of the Augmented View and then add the
columns, by clicking the C-button on the Augmented View:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_5b1e341d.gif" NAME="grafik13" ALIGN=LEFT WIDTH=162 HEIGHT=87 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In this example there are two columns, one named
TempNum and the other Quadruple. In order to type the SQL, just hit
the Edit SQL-button:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m72fe9998.gif" NAME="grafik14" ALIGN=LEFT WIDTH=583 HEIGHT=204 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">The view must first include the primary key and then a
matching field for each specified field. In future versions, Fullbase
will automatically generate fields based on SQL.</P>
<P LANG="zxx"><BR><BR>
</P>
<H2 LANG="zxx" CLASS="western">Controllers</H2>
<P LANG="zxx">A controller will result in code for CRUD operations to
all involved tables. Svelte components are created for:</P>
<P LANG="zxx">Filter &ndash; this is where your user can enter search
criteria and click the &quot;Search button&quot;.</P>
<P LANG="zxx">Search &ndash; this is the grid where your user will
see the search results. Your user can click a row which then loads
the details.</P>
<P LANG="zxx">Details &ndash; one item is shown in the details view
and your user can edit and also save.</P>
<P LANG="zxx">When creating a controller, you hover the table you
want to create it for and click either LU or E button (Lookup or
Extended, see below). If you want to create a specific controller,
you can just click LU and then rename the controller to a more
specific name.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_3eea8c49.gif" NAME="grafik18" ALIGN=LEFT WIDTH=216 HEIGHT=24 BORDER=0><BR CLEAR=LEFT>In
this example, we create a Lookup Controller for table Project. There
are three columns where queries are entered</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_7fbfeae3.gif" NAME="grafik17" ALIGN=LEFT WIDTH=642 HEIGHT=179 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In the filter column, you shall include tables that
will be populating drop-downs. In the example above, the user will be
able to search all Projects for a specific ProjectType. Since this is
a small table, we probably want to display that in a drop-down. In
order for Fullbase to draw a drop-down, all ProjectTypes must be read
&ndash; hence, include ProjectType table under Filter-column.</P>
<P LANG="zxx">To add a query, click the green + above.</P>
<P LANG="zxx">In the Search-column, you specify the root table in the
top and then all parent tables that is to be included in the filter
and also search-grid. In this example, we want to be able to search
for ProjectType also. All fields in the included tables are availble
to search for:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_63829d0a.gif" NAME="grafik19" ALIGN=LEFT WIDTH=642 HEIGHT=293 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">And you can specify exactly how to style the panel
(more on that later in the Templates section).</P>
<P LANG="zxx">When user hits Search, the search grid is shown. All
colums from all tables are shown:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_6252a69.gif" NAME="grafik20" ALIGN=LEFT WIDTH=642 HEIGHT=146 BORDER=0><BR CLEAR=LEFT>In
the Templates section, it is described how to hide certain columns
and also how to change titles and styling.</P>
<P LANG="zxx">The Details panel is also generated based on the query.
Every field can be edited by default and all fields are shown. This
is also described more in the Templates-section.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m1eb5a78e.gif" NAME="grafik21" ALIGN=LEFT WIDTH=642 HEIGHT=315 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In the Details query, it is important that all Parent
tables are included. In this case, Project only has one parent table
(ProjectType).</P>
<P LANG="zxx">When editing the Project, perhaps you want to show
ProjectType as a drop-down. In the same manner as for the
Filter-section, you need to add a new query (the right +-sign) and
include the table name.</P>
<H2 LANG="zxx" CLASS="western">Lookup Controllers</H2>
<P LANG="zxx">A good strategy would be to have a Lookup Controller
for each table, except many-to-many tables.</P>
<P LANG="zxx">A Lookup Controller is used in your final application
when your users are looking up data, e.g. If your GUI wants your user
to specify a user, and there are many users in the systems (more than
can fit into a drop-down), then your user can either use Quick Search
or Advanced Search to find the wanted user. This is when the Lookup
Controller comes into play.</P>
<P LANG="zxx">Also, if you create a very simple Lookup Controller for
an administrative function (e.g. Managing Departments or Roles), the
resulting code can be used for CRUD in your final application too.</P>
<H2 LANG="zxx" CLASS="western">Extended Controllers</H2>
<P LANG="zxx">In the case you use Grid layout, i.e you want to show
items in a table, like this:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m45bcfa42.gif" NAME="grafik15" ALIGN=LEFT WIDTH=642 HEIGHT=127 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">Then, when your user clicks the Add button or clicks a
row (= Edit row), then your user is getting redirected to a more
detailed view, where the row can be edited within a modal, like this:</P>
<P LANG="zxx"><BR><BR>
</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m52e3410a.gif" NAME="grafik16" ALIGN=LEFT WIDTH=642 HEIGHT=232 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">In this case, you create an Extended Controller of
Project_Person_Role, that will handle the details for one row. It's
very important that you include all parent tables.</P>
<H3 LANG="zxx" CLASS="western">Child tables</H3>
<P LANG="zxx">In the example project (Empty Project) which is
included in the installation package of Fullbase, you can check out
the controller named &quot;Project&quot;.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_383b76dc.gif" NAME="grafik22" ALIGN=LEFT WIDTH=642 HEIGHT=523 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">It is built in the same way as ProjectLookup, but has
some more data in it. First of all, the search grid includes the data
from the Augmented View. The Details also includes child tables.
Project_Person_Role is a many-to-many that connects Project to Person
and also stores which Role this person has in the project.</P>
<P LANG="zxx">So the query indicates that under Project we want all
Project_Person_Roles (not the last s, it is the name of the Entity
Framework list name) on the Project-object. For each of these, we
need to fetch all parent tables (Person and Role) and for each of
those, we can include more parent tables if we want to show these
values. Note that the third parent table (Project) is not included
here. It is not needed since Project is implied to be the one from
the level above.</P>
<P LANG="zxx">The GUI that is created will have the possibility to
add a new Project_Person_Role object under the Project. The ProjectID
will be pre-populated but your user must pick one Person and one
Role. Looking in the queries below, we have Role included, which
means your user will select this via a drop-down. The Person however
is not included, so your user will need to use Quick Search or
Advanced Search to select the person.</P>
<P LANG="zxx"><BR><BR>
</P>
<H2 LANG="zxx" CLASS="western">Details</H2>
<P LANG="zxx">When saving your project, Fullbase keeps track of all
fields that are included in your application. You can view all of
them in the Controller view, expand the DETAILS section:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m2b86ac98.gif" NAME="grafik23" ALIGN=LEFT WIDTH=463 HEIGHT=315 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">The fields are shown as cyan colored items. Each field
has a global path, e.g. Project.ProjectName. That is simply the path,
within this controller, where the field is located. The purple items
are containers. By clicking these, you will get to edit how the
fields are being shown.</P>
<P LANG="zxx">We can click Project.ProjectName, and then the details
editor is shown:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m4e12a583.gif" NAME="grafik24" ALIGN=LEFT WIDTH=607 HEIGHT=112 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">The text box is a default title. So everywhere in your
application when you show the ProjectName of table Project, this
should be presented as &quot;Project Name&quot;:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_48ceec1a.gif" NAME="grafik25" ALIGN=LEFT WIDTH=642 HEIGHT=63 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">The check-boxes will control where to show the field.
If you want your user to be able so search for this, you check
&quot;Inlucde in Filter&quot;.</P>
<P LANG="zxx">If you want the value to be included in the search
grid, you check &quot;Include in Search results&quot;.</P>
<P LANG="zxx">If you want the user to see and edit this value in
Details section &ndash; you check &quot;Include in Details&quot;.</P>
<P LANG="zxx">The last checkbox &quot;Include in QuickSearch&quot; is
only applicable for Lookup Controllers (in coming versions of
Fullbase, this checkbox will be hidden when not applicable). If you
want this column to be part of the free text search, you check
&quot;Include in QuickSearch&quot;.</P>
<H3 LANG="zxx" CLASS="western">Hide sections</H3>
<P LANG="zxx">It is possible to hide entire sections, by just
clicking &quot;Hide&quot; checkbox next to the container name. E.g.
The Project.ProjectType-container. If you include this container, it
will actually become possible to first select a ProjectType to the
Project, and then edit the ProjectType, e.g changing the name of the
ProjectType:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_20fbe4e.gif" NAME="grafik26" ALIGN=LEFT WIDTH=642 HEIGHT=320 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">As shown here, the project type &quot;By hour&quot;,
the project type name is &quot;By hour CHANGE!!&quot;. It is not
always that users should have this freedom, so in these cases, just
hit &quot;Hide&quot; checkbox next to the container and this info
gets hidden.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m1522c436.gif" NAME="grafik27" ALIGN=LEFT WIDTH=375 HEIGHT=59 BORDER=0><BR CLEAR=LEFT>The
users will now only be able to select which Project Type to use for
the Project &ndash; but not changing the ProjectType itself.</P>
<H2 LANG="zxx" CLASS="western">Templates</H2>
<P LANG="zxx">After following the steps previously, you have a pretty
good working prototype of your application. From now on, everything
is about making your application look exactly how you want!</P>
<P LANG="zxx">Fullbase uses a Template system. The templates that are
shipped with Fullbase are always visible in the GUI, so that you can
show the &quot;Factory reset&quot; template. Templates can be quite
finicky, but a tip is to compare the template and the resulting
Svelte-file that is generated. It can be mentioned that I have plans
to include an &quot;AI&quot; in future releases of Fullase, where you
can simply edit the Svelte/Typescript directly, and Fullbase will
understand what to update in the Template.</P>
<P LANG="zxx">Also, the Template concept only applies to
Svelte/Typescript today. It will soon be possible to manipulate the
Templates for backend code in later versions too.</P>
<P LANG="zxx">Checking the Details for Project.ProjectName:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m34d25fc3.gif" NAME="grafik28" ALIGN=LEFT WIDTH=610 HEIGHT=400 BORDER=0><BR CLEAR=LEFT>This
field is shown in Filter, Search and Details. The templates (cyan
colors) are possible to edit. If we hide this field from e.g. Filter,
the templates for Filter will no longer be applicable:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_548a6fe2.gif" NAME="grafik29" ALIGN=LEFT WIDTH=607 HEIGHT=362 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">Let's check out the Search templates, we have one for
SearchTh and one SearchTd. The Th is the header section and Td is
each row.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_5b2c5493.gif" NAME="grafik30" ALIGN=LEFT WIDTH=294 HEIGHT=116 BORDER=0><BR CLEAR=LEFT>There
are three ways of changing the markup. Either you change the
Default-template. This will impact all fields in your entire
application. You can do a &quot;One-off&quot;, which is that you do
one specific layout for this particular field only &ndash; it doesn't
affect anything else. The third option is that you create a Template
theme. You can name that theme and re-use it on other fields
throughout your application.</P>
<P LANG="zxx">If you need to check the built-in template, you can
click &quot;Factory reset&quot; and the shipped Fullbase Template is
shown.</P>
<P LANG="zxx">Let's do a One-off, and add a yellow color to the
header:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m58cd987a.gif" NAME="grafik31" ALIGN=LEFT WIDTH=354 HEIGHT=235 BORDER=0><BR CLEAR=LEFT><IMG SRC="Fullbase%20reference_html_1a9aa892.gif" NAME="grafik32" ALIGN=LEFT WIDTH=366 HEIGHT=229 BORDER=0><BR CLEAR=LEFT>Searching
in the application will render this header in yellow instead:</P>
<P LANG="zxx"><BR><BR>
</P>
<P LANG="zxx">Doing similar change on the Td:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m551aa494.gif" NAME="grafik33" ALIGN=LEFT WIDTH=560 HEIGHT=224 BORDER=0><BR CLEAR=LEFT>And
the blue color is shown in the search grid:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_40cdef45.gif" NAME="grafik34" ALIGN=LEFT WIDTH=364 HEIGHT=168 BORDER=0><BR CLEAR=LEFT>Clicking
on e.g. The root element, Project, a lot of different templates are
shown:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_3b8d9144.gif" NAME="grafik35" ALIGN=LEFT WIDTH=427 HEIGHT=503 BORDER=0><BR CLEAR=LEFT>There
are about five templates per section. Every single character in the
final Svelte/Typescript file has been generated from these Templates.
It is possible to add on your own Typescript code, add your own CSS
or change markup for everything.</P>
<H2 LANG="zxx" CLASS="western"></H2>
<H2 LANG="zxx" CLASS="western">Authorization</H2>
<P LANG="zxx">All authentication and authorization is done by your
own application based on your corporations policies. However,
Fullbase will assist in implementing your accesses. In order to
utlize this option, you can click the settings icon next to the Save
button in the top left corner. That will take you to the Settings
modal.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_7784d185.gif" NAME="grafik37" ALIGN=LEFT WIDTH=111 HEIGHT=44 BORDER=0><BR CLEAR=LEFT>Today,
the only things that can be edited is the roles. You can add roles,
change their names and delete via this option.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m15018f3.gif" NAME="grafik38" ALIGN=LEFT WIDTH=581 HEIGHT=207 BORDER=0><BR CLEAR=LEFT>The
roles that you specify here are reflected in following typescript
class on client:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_1f322c82.gif" NAME="grafik39" ALIGN=LEFT WIDTH=381 HEIGHT=128 BORDER=0><BR CLEAR=LEFT>This
class should not be changed.</P>
<P LANG="zxx">In your application, you create your own
UserAuthentication class that inherits the automatically generated:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_1890789e.gif" NAME="grafik40" ALIGN=LEFT WIDTH=573 HEIGHT=181 BORDER=0><BR CLEAR=LEFT>In
this class, you can store any type of information that you want.</P>
<P LANG="zxx">These two classes are also generated on the backend
side of the application. On the backend side, your authentication and
authorization is performed. For each user that logs in, you must set
the role booleans. When this is done, your user has been both
authenticated and authorized by your proprietary code, and you can
now use Fullbase functionality to hide/show/readonly every piece of
information.</P>
<P LANG="zxx">First level is on controller side. You can specify who
can see the page and in which level:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m5c387b0e.gif" NAME="grafik36" ALIGN=LEFT WIDTH=232 HEIGHT=223 BORDER=0><BR CLEAR=LEFT>Also,
for each field, you can click the AUTHORITIES tab:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m2d3662f4.gif" NAME="grafik41" ALIGN=LEFT WIDTH=611 HEIGHT=305 BORDER=0><BR CLEAR=LEFT>So
for instance, let's say that Default role cannot edit this field and
Guest cannot even see it:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_47ded55c.gif" NAME="grafik42" ALIGN=LEFT WIDTH=187 HEIGHT=151 BORDER=0><BR CLEAR=LEFT>And
I simulate being part of the Default role:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m4560cfd5.gif" NAME="grafik43" ALIGN=LEFT WIDTH=404 HEIGHT=105 BORDER=0><BR CLEAR=LEFT><BR><BR>
</P>
<P LANG="zxx">It can be mentioned that in the EmptyProject project, I
have made it possible to change your user's authorization by
ticking/un-ticking checkboxes.</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m78773b27.gif" NAME="grafik44" ALIGN=LEFT WIDTH=816 HEIGHT=237 BORDER=0><BR CLEAR=LEFT>Project
Name is now read-only.</P>
<P LANG="zxx">Let's try to change my role to Guest:</P>
<P LANG="zxx"><IMG SRC="Fullbase%20reference_html_m3a55aaa4.gif" NAME="grafik45" ALIGN=LEFT WIDTH=787 HEIGHT=307 BORDER=0><BR CLEAR=LEFT>Project
Name is hidden,. The layout of this can be modified.</P>
<P LANG="zxx"><BR><BR>
</P>
</BODY>
</HTML>