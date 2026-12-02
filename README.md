# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>
    <h1 align="center">My Slot Timetable</h1>
    <table border="1" cellpadding="10" cellspacing="0" align="center">
        <tr>
            <th>Day</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:00 - 12:00</th>
            <th>1:00 - 2:00</th>
            <th>2:00 - 3:00</th>
        </tr>
        <tr>
            <td>Monday</td>
            <td>Maths</td>
            <td>Physics</td>
            <td>Python</td>
            <td>English</td>
            <td>Lab</td>
        </tr>
        <tr>
            <td>Tuesday</td>
            <td>Physics</td>
            <td>Python</td>
            <td>Maths</td>
            <td>Lab</td>
            <td>English</td>
        </tr>
        <tr>
            <td>Wednesday</td>
            <td>Python</td>
            <td>Maths</td>
            <td>English</td>
            <td>Physics</td>
            <td>Lab</td>
        </tr>
        <tr>
            <td>Thursday</td>
            <td>English</td>
            <td>Lab</td>
            <td>Physics</td>
            <td>Maths</td>
            <td>Python</td>
        </tr>
        <tr>
            <td>Friday</td>
            <td>Lab</td>
            <td>English</td>
            <td>Maths</td>
            <td>Python</td>
            <td>Physics</td>
        </tr>
    </table>
</body>
</html>
```
# OUTPUT
<img width="938" height="797" alt="Screenshot 2026-12-02 100648" src="https://github.com/user-attachments/assets/e37303bd-aa16-43ae-b22d-34300d1a6cc1" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
