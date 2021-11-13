In the installation folder of Fullbase, the file Types.json can be used to add new types.

By default (in first version) there exist five types; string, nstring (utf-8 string), int, bool and date (date + time).

Each type has a fullbaseName, which is what you enter in the GUI of Fullbase. Then, there is a type name for SQL, for C# and TypeScript.

Lastly, one boolean to determine if the data type requires quotes, and one if it requires length. E.g. varchar requires both quotes and a length, e.g. varchar(100) or varchar(max), and the value must be put within quotes 'value'.

This is still quite experimental, if you encounter problems with this, like you're missing a datatype, and it doesn't work adding it in Types.json - contact me, and I'll compile a new minor-release of Fullbase for you in no-time! christian@fullbase.dev.