# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>My TimeTable</title>
        <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
    </head>
    <body>
        <table  border="3" cellspacing="6" cellpadding="5" align="center">
        
        <br>
        </br >
            
            <tr class="bg-primary">
                <th >Time</th>
                <th>8:00-9:30</th>
                <th >9:45-11:15</th>
                <th >11:30-12:15</th>
                <th >12:15-1:00</th>
                <th >1:15-2:45</th>
                <th >3:00-4:30</th>
                </tr>
            <tr>
            <tr class="bg-warning">
                <td >Monday</td>
                <td >Computer Architecture</td>
                <td>Calculus and Matrix Algebra</td>
                <td >-</td>
                <td >Mentor Hour</td>
                <td>-</td>
                <td >Engineering Modelling and Design</td>
            </tr>
            <tr class="bg-primary">
                <td >Tuesday</td>
                <td >Communative English</td>
                <td>Communative English</td>
                <td >-</td>
                <td >Mentor Hour</td>
                <td >Calculus and Matrix Algebra</td>
                <td >Engineering Modelling and Design</td>
            </tr>
            <tr class="bg-danger">
                <td >Wednesday</td>
                <td>-</td>
                <td >-</td>
                <td>-</td>
                <td >Mentor Hour</td>
                <td >-</td>
                <td >Python Programming</td>
            </tr>
            <tr class="bg-success">
                <td >Thursday</td>
                <td >Carrer Development Course</td>
                <td >-</td>
                <td >-</td>
                <td>Mentor Hour</td>
                <td >-</td>
                <td >Basic Engineering and Electronics</td>
            </tr>
            <tr class="bg-warning">
                <td>Friday</td>
                <td >Computer Architecture</td>
                <td >-</td>
                <td >-</td>
                <td >Mentor Hour</td>
                <td >Web Development</td>
                <td>Python Programming</td>
            </tr>
            <tr class="bg-primary">
                <td >Saturday</td>
                <td >-</td>
                <td >Web Development</td>
                <td >-</td>
                <td >Mentor Hour</td>
                <td >Web Development</td>
                <td >Python Programming</td>
            </tr>
         </table>
       
```


## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
