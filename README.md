## Ex09 Event Registration Web Application
## Date:12/12/2026
## Reg.no:26018361

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechFest 2026 - Event Registration</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, sans-serif;
        }
        body {
            background-color: #f4f4f5;
            color: #18181b;
        }
        header {
            background-color: #09090b;
            color: #ffffff;
            padding: 18px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid #a3e635;
        }
        header h1 {
            font-size: 22px;
        }
        header span.highlight {
            color: #a3e635;
        }
        .nav-links a {
            color: #a3e635;
            text-decoration: none;
            font-weight: bold;
            margin-left: 20px;
            font-size: 15px;
        }
        .section-box {
            max-width: 900px;
            width: 92%;
            margin: 30px auto;
        }
        .section-label {
            background-color: #09090b;
            color: #a3e635;
            display: inline-block;
            padding: 6px 14px;
            border-radius: 6px;
            font-size: 13px;
            font-weight: bold;
            margin-bottom: 12px;
        }
        .hero-box {
            background-color: #09090b;
            color: #ffffff;
            padding: 40px 35px;
            border-radius: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }
        .hero-text {
            max-width: 520px;
        }
        .hero-text h2 {
            font-size: 36px;
            margin-bottom: 12px;
        }
        .hero-text p {
            color: #a1a1aa;
            font-size: 16px;
            margin-bottom: 20px;
            line-height: 1.5;
        }
        .neon-btn {
            background-color: #a3e635;
            color: #09090b;
            border: none;
            padding: 12px 26px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 8px;
            text-decoration: none;
            display: inline-block;
            cursor: pointer;
        }
        .hero-badge {
            width: 160px;
            height: 160px;
            border-radius: 50%;
            border: 4px solid #a3e635;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #a3e635;
            font-weight: bold;
            font-size: 17px;
        }
        .event-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 18px;
            margin-top: 20px;
        }
        .ev-card {
            background: #ffffff;
            padding: 20px;
            border-radius: 12px;
            border: 1px solid #e4e4e7;
        }
        .ev-card h4 {
            margin-bottom: 6px;
        }
        .ev-card p {
            font-size: 14px;
            color: #52525b;
        }
        .form-card {
            background: #ffffff;
            max-width: 550px;
            margin: 0 auto;
            border-radius: 16px;
            overflow: hidden;
            border: 1px solid #e4e4e7;
            box-shadow: 0 6px 20px rgba(0,0,0,0.08);
        }
        .form-header {
            background-color: #09090b;
            color: #ffffff;
            padding: 20px;
            text-align: center;
        }
        .form-header h3 {
            color: #a3e635;
            font-size: 22px;
        }
        .form-body {
            padding: 26px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        .form-group label {
            display: block;
            font-weight: bold;
            margin-bottom: 6px;
            font-size: 14px;
        }
        .form-group input, .form-group select {
            width: 100%;
            padding: 11px 14px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 15px;
        }
        .confirm-card {
            background: #ffffff;
            max-width: 550px;
            margin: 0 auto;
            padding: 35px 30px;
            border-radius: 16px;
            text-align: center;
            border: 1px solid #e4e4e7;
            border-top: 6px solid #a3e635;
            box-shadow: 0 6px 20px rgba(0,0,0,0.08);
        }
        .check-circle {
            width: 65px;
            height: 65px;
            background-color: #a3e635;
            color: #09090b;
            border-radius: 50%;
            font-size: 34px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 15px;
        }
        .ticket-box {
            background-color: #f4f4f5;
            padding: 16px;
            border-radius: 10px;
            margin: 18px 0;
            text-align: left;
            font-size: 15px;
            line-height: 1.8;
            border: 1px dashed #71717a;
        }
        footer {
            background-color: #09090b;
            color: #a1a1aa;
            text-align: center;
            padding: 16px;
            margin-top: 40px;
            font-size: 14px;
        }
        footer b {
            color: #a3e635;
        }
    </style>
</head>
<body>

    <header id="home">
        <h1>TECHFEST <span class="highlight">2026</span></h1>
        <div class="nav-links">
            <a href="#home">01. Event Home</a>
            <a href="#register">02. Registration</a>
            <a href="#confirm">03. Confirmation</a>
        </div>
    </header>

    <!-- SECTION 1: Event Homepage -->
    <div class="section-box">
        <div class="section-label">SCREEN 01 : EVENT HOMEPAGE</div>
        <div class="hero-box">
            <div class="hero-text">
                <h2>Build what's <span class="highlight">next.</span></h2>
                <p>Join TechFest 2026 at Saveetha Engineering College. Participate in coding hackathons, UI/UX design sprints, and technical workshops.</p>
                <a href="#register" class="neon-btn">Register Now &darr;</a>
            </div>
            <div class="hero-badge">
                DEC 20, 2026<br>SEC CAMPUS
            </div>
        </div>

        <div class="event-cards">
            <div class="ev-card">
                <h4>Build Sprint</h4>
                <p>24-hour web application & prototype hackathon for innovators.</p>
            </div>
            <div class="ev-card">
                <h4>Design Lab</h4>
                <p>Create interactive UI/UX prototypes using Figma tools.</p>
            </div>
            <div class="ev-card">
                <h4>Tech Showcase</h4>
                <p>Present live projects and win exciting prizes & certificates.</p>
            </div>
        </div>
    </div>

    <!-- SECTION 2: Participant Registration -->
    <div id="register" class="section-box">
        <div class="section-label">SCREEN 02 : PARTICIPANT REGISTRATION</div>
        <div class="form-card">
            <div class="form-header">
                <h3>Participant Registration</h3>
                <p style="font-size: 13px; color: #d4d4d8; margin-top: 4px;">TechFest 2026 Official Entry Form</p>
            </div>
            <div class="form-body">
                <form action="#confirm">
                    <div class="form-group">
                        <label>Full Name</label>
                        <input type="text" value="PRIYADHARSHINI D" required>
                    </div>
                    <div class="form-group">
                        <label>Register Number</label>
                        <input type="text" placeholder="Enter register number" required>
                    </div>
                    <div class="form-group">
                        <label>Email ID</label>
                        <input type="email" placeholder="Enter email address" required>
                    </div>
                    <div class="form-group">
                        <label>Phone Number</label>
                        <input type="tel" placeholder="Enter phone number" required>
                    </div>
                    <div class="form-group">
                        <label>Select Event</label>
                        <select>
                            <option>Build Sprint</option>
                            <option>Design Lab</option>
                            <option>Tech Showcase</option>
                        </select>
                    </div>
                    <a href="#confirm" class="neon-btn" style="width: 100%; text-align: center;">Submit Registration</a>
                </form>
            </div>
        </div>
    </div>

    <!-- SECTION 3: Registration Confirmation -->
    <div id="confirm" class="section-box">
        <div class="section-label">SCREEN 03 : REGISTRATION CONFIRMATION</div>
        <div class="confirm-card">
            <div class="check-circle">&#10003;</div>
            <h2 style="font-size: 28px; margin-bottom: 8px;">You're registered!</h2>
            <p style="color: #52525b;">Your seat for TechFest 2026 has been confirmed.</p>

            <div class="ticket-box">
                <div><strong>Registration ID:</strong> #TF2026-8492</div>
                <div><strong>Participant Name:</strong> PRIYADHARSHINI D</div>
                <div><strong>Selected Event:</strong> Build Sprint</div>
                <div><strong>Venue:</strong> Saveetha Engineering College</div>
            </div>

            <a href="#home" class="neon-btn">Back to Top &uarr;</a>
        </div>
    </div>

    <footer>
~~~

## OUTPUT:
<img width="1082" height="341" alt="Screenshot 2026-12-09 161431" src="https://github.com/user-attachments/assets/09a57027-de0a-423e-ac9f-5138b168b983" />
<img width="1906" height="679" alt="Screenshot 2026-12-09 161322" src="https://github.com/user-attachments/assets/f51ebce9-730b-485c-8fff-1e238ebdf616" />
<img width="1903" height="909" alt="Screenshot 2026-12-09 161341" src="https://github.com/user-attachments/assets/d3d48837-781d-444c-b9eb-0ae98de8117f" />
<img width="1901" height="701" alt="Screenshot 2026-12-09 161410" src="https://github.com/user-attachments/assets/c490094a-8351-4087-b72e-0e82ceb289a5" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
