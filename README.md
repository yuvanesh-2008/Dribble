# Project Responsive Web Design using Bootstrap
## Date:07-12-2026

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Insert the necessary CSS and JavaScript files as external in order to use Bootstrap.

### Step 5:
Create a HTML file and include the needed Bootstrap components.

### Step 6:
Publish the website in the LocalHost.

## PROGRAM :
``````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background-color: #f4f7fc;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #212529;
        }

        .page-header {
            background: linear-gradient(135deg, #0d6efd, #6610f2);
            color: white;
            padding: 35px 15px;
            border-radius: 12px;
        }

        .section-title {
            color: #0d6efd;
            font-weight: bold;
        }

        .table th {
            white-space: nowrap;
            vertical-align: middle;
        }

        .table td {
            vertical-align: middle;
        }

        .lunch {
            background-color: #ffc107 !important;
            font-weight: bold;
            color: #212529;
        }

        .free-slot {
            background-color: #d1e7dd !important;
        }

        footer {
            background-color: #212529;
            color: white;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-dark">
    <div class="container">

        <a class="navbar-brand fw-bold" href="#">
            Student Timetable
        </a>

        <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#navbarMenu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarMenu">

            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link active" href="#home">Home</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#timetable">Timetable</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#subjects">Subjects</a>
                </li>
            </ul>

        </div>
    </div>
</nav>

<!-- Main Content -->
<div class="container my-4" id="home">

    <!-- Header Section -->
    <div class="page-header text-center mb-4">

        <img src="logo.png"
             class="img-fluid mb-3"
             alt="College Logo"
             style="max-height:120px;">

        <h2 class="fw-bold">
            SLOT TIME TABLE
        </h2>

        <h5>
            STUDENT NAME - ROLL NO.
        </h5>

        <p class="mb-0">
            Academic Weekly Schedule
        </p>

    </div>

    <!-- Timetable Section -->
    <section id="timetable" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Weekly Timetable
        </h3>

        <div class="card shadow-sm">

            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered
                                  table-striped table-hover
                                  text-center align-middle">

                        <thead class="table-primary">
                            <tr>
                                <th>Day</th>
                                <th>8-10</th>
                                <th>10-12</th>
                                <th>12-1</th>
                                <th>1-3</th>
                                <th>3-5</th>
                            </tr>
                        </thead>

                        <tbody>

                            <tr>
                                <th>MONDAY</th>
                                <td class="free-slot">FREE SLOT</td>
                                <td>WEB APP</td>
                                <td rowspan="6" class="lunch">
                                    L<br>U<br>N<br>C<br>H
                                </td>
                                <td>PYTHON</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>TUESDAY</th>
                                <td class="free-slot">FREE SLOT</td>
                                <td>STATISTICS</td>
                                <td>ENGLISH</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>WEDNESDAY</th>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td>MENTOR</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>THURSDAY</th>
                                <td>MACHINE</td>
                                <td>STATISTICS</td>
                                <td>ENGLISH</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>FRIDAY</th>
                                <td>MACHINE</td>
                                <td>PYTHON</td>
                                <td>C PROGRAM</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>SATURDAY</th>
                                <td>STATISTICS</td>
                                <td>C PROGRAM</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td>WEB APP</td>
                            </tr>

                        </tbody>

                    </table>

                </div>
            </div>
        </div>
    </section>

    <!-- Subject Details Section -->
    <section id="subjects" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Subject Details
        </h3>

        <div class="card shadow-sm">

            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered
                                  table-hover text-center">

                        <thead class="table-dark">
                            <tr>
                                <th>S.NO</th>
                                <th>SUBJECT CODE</th>
                                <th>SUBJECT NAME</th>
                            </tr>
                        </thead>

                        <tbody>

                            <tr>
                                <th>1.</th>
                                <td>4S3-1</td>
                                <td>PYTHON PROGRAMMING</td>
                            </tr>

                            <tr>
                                <th>2.</th>
                                <td>4V1-2</td>
                                <td>COMMUNICATION ENGLISH</td>
                            </tr>

                            <tr>
                                <th>3.</th>
                                <td>4I3-1</td>
                                <td>INTRODUCTION TO MACHINE LEARNING</td>
                            </tr>

                            <tr>
                                <th>4.</th>
                                <td>4L1-1</td>
                                <td>FUNDAMENTALS OF C PROGRAMMING</td>
                            </tr>

                            <tr>
                                <th>5.</th>
                                <td>4M3-1</td>
                                <td>STATISTICS AND NUMERICAL METHODS</td>
                            </tr>

                            <tr>
                                <th>6.</th>
                                <td>6J1-1</td>
                                <td>
                                    FUNDAMENTALS OF WEB APPLICATION
                                    DEVELOPMENT
                                </td>
                            </tr>

                        </tbody>

                    </table>

                </div>
            </div>
        </div>
    </section>

</div>

<!-- Footer -->
<footer class="text-center">

    <div class="container">
        <h5>Student Timetable</h5>

        <p class="mb-1">
            Designed using HTML, CSS and Bootstrap 5
        </p>

        <p class="mb-0">
            &copy; 2026 Student Timetable. All Rights Reserved.
        </p>
    </div>

</footer>

<!-- Bootstrap JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
</script>

</body>
</html>
``````


## OUTPUT:
![alt text](<Screenshot 2026-12-07 200428.png>)
![alt text](<Screenshot 2026-12-07 200443.png>)

## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
