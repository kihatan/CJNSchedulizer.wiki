<b>NOTE: Using this project, the table with all the data must be named 'shows'</b>
<br>
This project needs a very specifically set up database to work properly.  It can use any number of entries, but needs to be set up in the following way:

<table align="center">
<tr>
<td>ID</td>
<td>NAME</td>
<td>TYPE</td>
<td>START</td>
<td>FINISH</td>
<td>LOCATION</td>
<td>PERSON1</td>
<td>PERSON2</td>
<td>LINK</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

Where:<br>
ID:  The primary key of the database that lists the shows in order<br>
NAME:  The name of the show that the user will sign up for<br>
TYPE:  This became useless during development, but helps the user organize by event type<br>
START:  The start time of the event in minutes relative to 12AM (ex. 6:00 AM == 3600)<br>
FINISH:  The finish time of the event in minutes relative to 12AM<br>
LOCATION:  Where the event takes place<br>
PERSON1:  The first person signing up for a shift at the event<br>
PERSON2:  The second person signing up for a shift at the event<br>
LINK:  A YouTube link that will be navigated to in the embedded video when the link is clicked<br>

The easiest way to do this is to make a .csv and upload it to the website or your localhost.

<b>NOTE: PERSON1, PERSON2, and LINK need to be set to 'none' by default, otherwise the application will output that people are in those shifts and assign a faulty link to the links.</b>

It is important to clearly fill in the TYPE column with either "Show", "Movie", "Panel", "Event", or "Table".  If these labels are not used, the application will not display them.