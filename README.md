# Ex09 Event Registration Web Application
# Date:03/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #f0f4f8;
            font-family: Arial, sans-serif;
        }

        .header {
            background: linear-gradient(135deg, #172554, #2563eb);
            color: white;
            padding: 35px;
            text-align: center;
        }

        .form-box {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .btn-custom {
            background-color: #2563eb;
            color: white;
        }

        .btn-custom:hover {
            background-color: #172554;
            color: white;
        }

        footer {
            background: #172554;
            color: white;
            padding: 15px;
            text-align: center;
            margin-top: 40px;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <div class="header">
        <h1>EVENT REGISTRATION</h1>
        <p>Register Now and Be Part of the Event!</p>
    </div>

    <!-- Event Details -->
    <div class="container mt-4">
        <div class="card mb-4">
            <div class="card-body text-center">
                <h2 class="text-primary">TECH FEST 2026</h2>
                <p>Join us for an exciting technical event!</p>
                <p><strong>Date:</strong> 20 December 2026</p>
                <p><strong>Time:</strong> 10:00 AM - 4:00 PM</p>
                <p><strong>Venue:</strong> College Auditorium</p>
            </div>
        </div>

        <!-- Registration Form -->
        <div class="row justify-content-center">
            <div class="col-md-7">
                <div class="form-box">

                    <h3 class="text-center mb-4">Registration Form</h3>

                    <form onsubmit="registerEvent(event)">

                        <div class="mb-3">
                            <label class="form-label">Full Name</label>
                            <input type="text" class="form-control"
                            placeholder="Enter your name" required>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Email Address</label>
                            <input type="email" class="form-control"
                            placeholder="Enter your email" required>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Mobile Number</label>
                            <input type="tel" class="form-control"
                            placeholder="Enter mobile number"
                            pattern="[0-9]{10}" required>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">College Name</label>
                            <input type="text" class="form-control"
                            placeholder="Enter college name" required>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Department</label>
                            <select class="form-select" required>
                                <option value="">Select Department</option>
                                <option>CSE</option>
                                <option>IT</option>
                                <option>ECE</option>
                                <option>EEE</option>
                                <option>Mechanical</option>
                            </select>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Select Event</label>
                            <select class="form-select" required>
                                <option value="">Choose an event</option>
                                <option>Web Development</option>
                                <option>Paper Presentation</option>
                                <option>Coding Competition</option>
                                <option>Quiz Competition</option>
                            </select>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Gender</label><br>
                            <input type="radio" name="gender" value="Male" required>
                            Male

                            <input type="radio" name="gender" value="Female" class="ms-3">
                            Female
                        </div>

                        <div class="mb-3">
                            <input type="checkbox" required>
                            I agree to participate in this event.
                        </div>

                        <div class="text-center">
                            <button type="submit" class="btn btn-custom w-100">
                                Register Now
                            </button>
                        </div>

                    </form>

                    <div id="message" class="alert alert-success mt-3"
                    style="display:none;">
                        Registration submitted successfully!
                    </div>

                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p class="mb-0">© 2026 Tech Fest | Event Registration</p>
    </footer>

    <script>
        function registerEvent(event) {
            event.preventDefault();

            document.getElementById("message").style.display = "block";

            event.target.reset();
        }
    </script>

</body>
</html>
```
# OUTPUT:<img width="1590" height="923" alt="Screenshot 2026-12-08 080045" src="https://github.com/user-attachments/assets/4cea61c0-1811-44d4-b24c-3f42c7af3d8b" />
<img width="1087" height="816" alt="Screenshot 2026-12-08 080102" src="https://github.com/user-attachments/assets/c171f016-d000-41a0-8546-caf7595f6b74" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
