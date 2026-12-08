# Ex08 CAMU Schedule using Bootstrap
## Date:8/12/2026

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
boot.html

<html>
    <head>
        <title>CLASS TIME TABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>
            <h1><i>CLASS TIME TABLE-ASHIK BASHA</i><b>26018692</b></h1>
        <table class = "table table-bordered">
            <tr class = "bg-success">
                <th><i>day/time</i></th>
                <th><i>monday</i></th>
                <th><i>tuesday</i></th>
                <th><i>wednesday</i></th>
                <th><i>thursday</i></th>
                <th><i>friday</i></th>
                <th><i>saturday</i></th>
            </tr>
            <tr class = "bg-info">
                <td ><b>8-9.30</b></td>
                <td align="center">SE</td>
                <td >FREE SLOT</td>
                <td align="center">FWAD</td>
                <td align="center">CA</td>
                <td align="center">SNM</td>
                <td>FREE SLOT</td>
            </tr>
            <tr class = "bg-danger">
                <td ><b>9.45-11.14</b></td>
                <td align="center">FWAD</td>
                <td align="center">CA</td>
                <td >FREE SLOT</td>
                <td align="center">SE</td>
                <td >FREE SLOT</td>
                <td align="center">SNM</td>
            </tr>
            <tr class = "bg-warning">
                <td><b>11.14-1.14</b></td>
                <td colspan="6" align="center">LUNCH BREAK</td>
            </tr>
            <tr class = "bg-secondary">
                <td><b>1.15-2.44</b></td>
                <td >FREE SLOT</td>
                <td align="center">FWAD</td>
                <td >FREE SLOT</td>
                <td align="center">JLN5B</td>
                <td >FREE SLOT</td>
                <td align="center">JLN5B</td>
            </tr>
            <tr class = "bg-primary">
                <td><b>3.00-4.30</b></td>
                <td>FREE SLOT</td>
                <td >FREE SLOT</td>
                <td align="center">PYTHON</td>
                <td >FREE SLOT</td>
                <td align="center">PYTHON</td>
                <td align="center">PYTHON</td>
            </tr>
        </table><br>
        <table class = "table table-bordered">
            <tr class = "bg-success">
                <th><i>S.No.</i></th>
                <th><i>Subject code</i></th>
                <th><i>Subject name</i></th>
            </tr>
            <tr class = "bg-info">
                <td>1</td>
                <td>19CS408</td>
                <td>Software Engineering(SE)</td>
            </tr>
            <tr class = "bg-danger">
                <td>2</td>
                <td>19AI1414</td>
                <td>Fundamentals of Web Application Development(FWAD)</td>
            </tr>
            <tr class = "bg-warning">
                <td>3</td>
                <td>19CS305</td>
                <td>Computer Architecture(CA)</td>
            </tr>
            <tr class = "bg-secondary">
                <td>4</td>
                <td>19AI301</td>
                <td>PYTHON</td>
            </tr>
            <tr class = "bg-primary">
                <td>5</td>
                <td>19GE624</td>
                <td>Japanese Language N5 Basic(JLN5B)</td>
            </tr>
            <tr class = "bg-success">
                <td>6</td>
                <td>19MA211</td>
                <td>Statistics and Numerical Methods(SNM)</td>
            </tr>
        </table>
        </center>
    </body>


</html>

```


## OUTPUT:
![alt text](<ashik/myapp/static/Screenshot 2026-12-08 135818.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
