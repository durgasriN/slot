# Ex02 Time Table
## Date:26.11.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''<html>
    <head>
        <title>SCHEDULE</title>
    </head>
    <body bgcolor="lavender">
        
            <h1 align="left"><img src="logo.png" width="400" height="100"></h1>
            
            <h2>SCHEDULE:DURGASRI N (26019019)</h2>
        
        <table border="2" bgcolor="pink">
            <tr bgcolor="lightgreen">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr>
                <th bgcolor="orange">8-9.30</th>
                <th>software</th>
                <th>FREE</th>
                <th>MAT</th>
                <th>Python</th>
                <th>Python</th>
                <th>MAT</th>
            </tr>
            <tr>
                <th bgcolor="orange">9.45-11.15</th>
                <th>PYT</th>
                <th>WEB</th>
                <th colspan="2">FREE</th>
                <th>software</th>
                <th>Web</th>
                <th>EDM</th>
            </tr>
            <tr>
                <th bgcolor="orange">11.30-12.15</th>
                <th colspan="6">MENTOR MEET</th>
            </tr>
            <tr>
                <th bgcolor="orange">1.15-2.45</th>
                <th>WEB</th>
                <th>FREE</th>
                <th>FREE</th>
                <th>EDM</th>
                <th colspan="2">FREE</th>
                <th>BEEE</th>

            </tr>
            <tr>
            
        </table>
        <br><br>

    <table border="3" bgcolor="yellow">
            <tr bgcolor="light green">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th align="center">Subject Name</th>

            </tr>
            <tr>
                <th>1.</th>
                <th>19MA201</th>
                <th>Calculus and matrix algebra(MAT)</th>

            </tr>
            <tr>
                <th>2.</th>
                <th>19AI414</th>
                <th>Fundamentals of Web Application Development(WEB)</th>

            </tr>
            <tr>
                <th>3.</th>
                <th>19CS408</th>
                <th>software engineering(SE)</th>
                
            </tr>
            <tr>
                <th>4.</th>
                <th>19AI301</th>
                <th>Python programming(PYT)</th>


            </tr>
             <tr>
                <th>5.</th>
                <th>19EY708</th>
                <th>Engineering designing and modelling(EDM)</th>

             </tr>
             <tr>
                <th>6.</th>
                <th>19EE305</th>
                <th>Basic Electrical, Electronics and Measurement Engineering(BEEE)</th>
             </tr>
        </table>

        

    </body>
</html>
'''

## OUTPUT
![alt text](<Screenshot 2026-11-26 104135.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
