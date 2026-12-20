# Ex09 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration.


EX09 – EVENT REGISTRATION WEB APPLICATION
=========================================

AIM:
To design, develop and deploy a web application for event registration.


DESIGN STEPS:

Step 1: Create a new frame in Figma.

Step 2: Select any one preset size of your choice.

Step 3: Select the required shapes and design elements.

Step 4: Import images as needed.

Step 5: Create pages based on requirements and link them.

Step 6: Validate the HTML and CSS code.

Step 7: Publish the website using the given URL.


DESIGN TOOL:
Figma


CODE:

Create a file named event.html and enter the following code.

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>

    <style>
        body {
            font-family: Arial;
            background-color: #eaf2f8;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #1a5276;
            color: white;
            text-align: center;
            padding: 20px;
        }

        .container {
            width: 350px;
            margin: 30px auto;
            background-color: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 0 10px gray;
        }

        h2 {
            text-align: center;
            color: #1a5276;
        }

        input, select, textarea {
            width: 100%;
            padding: 10px;
            margin: 8px 0 15px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            background-color: #1a5276;
            color: white;
            padding: 12px;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }

        button:hover {
            background-color: #2874a6;
        }

        footer {
            background-color: #1a5276;
            color: white;
            text-align: center;
            padding: 12px;
        }
    </style>
</head>

<body>

    <header>
        <h1>EVENT REGISTRATION</h1>
        <p>Register Now and Be Part of the Event!</p>
    </header>

    <div class="container">

        <h2>Registration Form</h2>

        <form onsubmit="register(event)">

            <label>Full Name:</label>
            <input type="text" id="name"
                   placeholder="Enter your name" required>

            <label>Email:</label>
            <input type="email" id="email"
                   placeholder="Enter your email" required>

            <label>Phone Number:</label>
            <input type="tel" id="phone"
                   placeholder="Enter phone number"
                   pattern="[0-9]{10}" required>

            <label>Select Event:</label>
            <select id="event" required>
                <option value="">Choose an event</option>
                <option>Web Development Workshop</option>
                <option>Technical Symposium</option>
                <option>Paper Presentation</option>
                <option>Cultural Fest</option>
            </select>

            <label>Comments:</label>
            <textarea id="comments"
                      placeholder="Enter your comments"></textarea>

            <button type="submit">Register Now</button>

        </form>

        <p id="message"></p>

    </div>

    <footer>
        <p>&copy; 2026 Event Registration. All Rights Reserved.</p>
    </footer>

    <script>
        function register(event) {
            event.preventDefault();

            let name = document.getElementById("name").value;

            document.getElementById("message").innerHTML =
                "Thank you, " + name +
                "! Your registration is successful.";

            document.getElementById("message").style.color = "green";

            document.querySelector("form").reset();
        }
    </script>

</body>
</html>


EXECUTION:

Step 1: Open Notepad.

Step 2: Copy and paste the above HTML code.

Step 3: Save the file as event.html.

Step 4: Open the saved file using Google Chrome.

Step 5: Enter the registration details and click Register Now.


OUTPUT:

The Event Registration webpage displays:

1. Event Registration heading.
2. Registration form.
3. Name and email fields.
4. Phone number field.
5. Event selection dropdown.
6. Comments section.
7. Register Now button.
8. Successful registration message.


RESULT:

Thus, the Event Registration Web Application was
successfully designed and developed using HTML, CSS
and JavaScript.





## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
