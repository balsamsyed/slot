# Ex03 Time Table
## Date:02/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>

<center>
    <img src="/static/logo.png" height="100" width="540">
</center>

<br>

<table align="center" width="540" cellspacing="2"
       cellpadding="4" border="5" bgcolor="cyan">

    <caption>
        <b>SLOT TIME TABLE - ANKIT SINGH S</b>
    </caption>

    <tr align="center">
        <th bgcolor="yellow">Day/Time</th>
        <th bgcolor="yellow">Monday</th>
        <th bgcolor="yellow">Tuesday</th>
        <th bgcolor="yellow">Wednesday</th>
        <th bgcolor="yellow">Thursday</th>
        <th bgcolor="yellow">Friday</th>
    </tr>

    <tr align="center">
        <th bgcolor="yellow">8-10</th>
        <td>FUNDAMENTALS OF C PROGRAMMING</td>
        <td>COMMUNICATIVE ENGLISH</td>
        <td>PHYSICS FOR QUANTUM COMPUTATION</td>
        <td>STATISTICS AND NUMERICAL METHODS</td>
        <td>FUNDAMENTALS OF C PROGRAMMING</td>
    </tr>

    <tr align="center">
        <th bgcolor="yellow">10-12</th>
        <td>FREE SLOT</td>
        <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
        <td>FREE SLOT</td>
        <td>STATISTICS AND NUMERICAL METHODS</td>
    </tr>

    <tr align="center">
        <th bgcolor="yellow">12-1</th>
        <th colspan="5">L U N C H</th>
    </tr>

    <tr align="center">
        <th bgcolor="yellow">1-3</th>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>COMMUNICATIVE ENGLISH</td>
        <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        <td>SOFT SKILLS</td>
    </tr>

    <tr align="center">
        <th bgcolor="yellow">3-5</th>
        <td>STATISTICS AND NUMERICAL METHODS</td>
        <td>FREE SLOT</td>
        <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        <td>PHYSICS FOR QUANTUM COMPUTATION</td>
        <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
    </tr>

</table>

<br><br>

<table align="center" border="2" cellpadding="5"
       cellspacing="0" width="540">

    <tr bgcolor="lightgray">
        <th>S.No.</th>
        <th>Subject Name</th>
    </tr>

    <tr>
        <td align="center">1</td>
        <td>Fundamentals of Web Application Development</td>
    </tr>

    <tr>
        <td align="center">2</td>
        <td>Fundamentals of C Programming</td>
    </tr>

    <tr>
        <td align="center">3</td>
        <td>Communicative English</td>
    </tr>

    <tr>
        <td align="center">4</td>
        <td>Principles of Chemistry in Engineering</td>
    </tr>

    <tr>
        <td align="center">5</td>
        <td>Statistics and Numerical Methods</td>
    </tr>

    <tr>
        <td align="center">6</td>
        <td>Physics for Quantum Computation</td>
    </tr>

    <tr>
        <td align="center">7</td>
        <td>Soft Skills</td>
    </tr>

</table>

</body>
</html>
'''





## OUTPUT
![alt text](<Screenshot 2026-12-01 140407.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
