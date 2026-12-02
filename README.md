# Ex08 Event Registration Web Application
## Date:02/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

Step 1: Project Title

Event Registration Web Application.

Step 2: Description

To design, develop, and deploy a user-friendly event registration web application using Figma. The application allows users to explore upcoming events, view event details, and register for events through a simple and attractive interface.

Step 3: Objectives
1. To design an attractive event registration website.
2. To display upcoming events.
3. To provide event details.
4. To allow users to register online.
5. To create a user-friendly interface.
Step 4: Technologies Used
1. Figma
2. HTML
3. CSS
4. JavaScript
Step 5: Features
1. Home Page.
2. Upcoming Events.
3. Event Details.
4. Registration Form.
5. Name and Email Fields.
6. Submit Button.
7. Registration Confirmation.
Step 6: Design Process
1. Open Figma.
2. Create a new design file.
3. Select a desktop frame.
4. Design the home page.
5. Add event cards and images.
6. Create a registration form.
7. Add buttons and navigation.
8. Connect pages using Prototype mode.
Step 7: Expected Output

An attractive event registration website displaying upcoming events, event details, registration forms, and confirmation messages.
## CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f4ff;
            margin: 0;
            text-align: center;
        }

        header {
            background: #4b35a8;
            color: white;
            padding: 25px;
        }

        .container {
            background: white;
            width: 350px;
            margin: 40px auto;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #ccc;
        }

        input, select {
            width: 90%;
            padding: 12px;
            margin: 10px;
            border: 1px solid #aaa;
            border-radius: 5px;
        }

        button {
            background: #4b35a8;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #302078;
        }

        #message {
            color: green;
            font-weight: bold;
        }
    </style>
</head>

<body>

<header>
    <h1>Event Registration</h1>
    <p>Register for your favourite events!</p>
</header>

<div class="container">

    <h2>Register Now</h2>

    <form onsubmit="registerEvent(event)">

        <input type="text" id="name"
            placeholder="Enter Your Name" required>

        <input type="email" id="email"
            placeholder="Enter Your Email" required>

        <input type="tel" id="phone"
            placeholder="Enter Phone Number"
            pattern="[0-9]{10}" required>

        <select id="event" required>
            <option value="">Select Event</option>
            <option>Technical Workshop</option>
            <option>Web Development</option>
            <option>Hackathon</option>
            <option>Cultural Event</option>
        </select>

        <br><br>

        <button type="submit">Register</button>

    </form>

    <p id="message"></p>

</div>

<script>
    function registerEvent(e) {
        e.preventDefault();

        let name = document.getElementById("name").value;
        let event = document.getElementById("event").value;

        document.getElementById("message").innerHTML =
            "Thank You " + name +
            "! Registration Successful for " + event + ".";

        document.querySelector("form").reset();
    }
</script>

</body>
</html>


## OUTPUT:
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/8900225b-af24-4199-a167-13587d37660a" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
