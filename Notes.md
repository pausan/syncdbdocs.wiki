
Please read this article before synching comments back to the database. 
https://federico-razzoli.com/mysql-danger-comments-and-alter-table

MySQL can be tricky since comments require us to repeat the whole column definition.
Index comments should only be synced if not redefined in the text field, since requires to drop the index and recreate it, and that can be time-consuming and make the database go slow for a while.
