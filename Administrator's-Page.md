<b>NOTE: The table MUST be named 'login' for this to work.</b>
<br>
This project includes a very simple administrator's page so that the table may easily be changed to fix any error or easily fill in names where need be.  It also includes a button that will clear the person data in PERSON1 and PERSON2. To get into the page, there is a link in the bottom left corner labeled "fix table" that needs to be clicked. The user is prompted to fill in the username and password to access the page. While the username and password are stored in a table, it would be useful to use Flask-auth if this is used for any important information.<br>

The table is simply:

<table align="center"><tr><td>username</td><td>password</td></tr><tr><td></td><td></td></tr></table>

where the only accepted username and password are located in the second row.  
<br>
