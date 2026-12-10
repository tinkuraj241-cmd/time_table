# Ex04 Time Table
# Date:02-11-2026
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

<html>
<head>
    <meta charset="UTF-8">
    <title>Semester Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }

        .header-images {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-bottom: 20px;
        }

        .header-images img {
            height: 80px;
            width: auto;
        }

        table {
            border-collapse: collapse;
            width: 90%;
            margin: 0 auto;
        }

        th {
            background-color: #9ee7ff;
        }

        th, td {
            padding: 10px;
            text-align: center;
            border: 1px solid #333;
        }
    </style>
</head>

<body>

    <div class="header-images">
        <img src="/static/svaeetha image.png" alt="Saveetha Logo">
        <img src="/static/header.jpeg" alt="Header">
        <img src="/static/name.jpeg" alt="Name and Register Number">
    </div>

    <table>
        <tr>
            <th>Days</th>
            <th>8-9:30</th>
            <th>9:30-11:30</th>
            <th>11:30-1:15</th>
            <th>1:30-2:45</th>
            <th>3:00-4:30</th>
        </tr>

        <tr>
            <td>Monday</td>
            <td>Fundamentals of Web Applications</td>
            <td>Python Programming</td>
            <td rowspan="6">B<br>R<br>E<br>A<br>K</td>
            <td>-</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td>Tuesday</td>
            <td>Fundamentals of Web Applications</td>
            <td>Engineering Designing and Modelling</td>
            <td>-</td>
            <td>German A1 Basic</td>
        </tr>

        <tr>
            <td>Wednesday</td>
            <td>Statics and Numerical Methods</td>
            <td>-</td>
            <td>-</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td>Thursday</td>
            <td>Python Programming</td>
            <td>-</td>
            <td>-</td>
            <td>German A1 Basic</td>
        </tr>

        <tr>
            <td>Friday</td>
            <td>Python Programming</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>

        <tr>
            <td>Saturday</td>
            <td>Statics and Numerical Methods</td>
            <td>Engineering Designing and Modelling</td>
            <td>Fundamentals of Web Applications</td>
            <td>-</td>
        </tr>
    </table>

</body>
</html>


```
# OUTPUT
![alt text](<Screenshot 2026-12-08 123522.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
