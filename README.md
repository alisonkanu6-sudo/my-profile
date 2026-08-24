# my-profile
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Intern Profile | Jamila Mayonin Mansaray</title>
    <style>
        :root {
            --primary-orange: #FF6B00;
            --dark-grey: #333;
            --light-grey: #f4f4f4;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--light-grey);
            color: var(--dark-grey);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .profile-card {
            background: white;
            width: 90%;
            max-width: 400px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            overflow: hidden;
            text-align: center;
            padding-bottom: 30px;
        }
        .header-bg {
            background-color: var(--primary-orange);
            height: 100px;
            position: relative;
        }
        .logo {
            width: 50px;
            position: absolute;
            top: 10px;
            right: 10px;
        }
        .profile-img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 5px solid white;
            margin-top: -75px;
            object-fit: cover;
            position: relative;
        }
        h1 {
            margin: 15px 0 5px;
            font-size: 1.5rem;
        }
        .title {
            color: var(--primary-orange);
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
        }
        .bio {
            padding: 0 30px;
            font-size: 0.95rem;
            line-height: 1.6;
            margin: 20px 0;
        }
        .contact-btn {
            display: inline-block;
            background-color: var(--primary-orange);
            color: white;
            text-decoration: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-weight: bold;
            transition: background 0.3s;
        }
        .contact-btn:hover {
            background-color: #e66000;
        }
    </style>
</head>
<body>

    <div class="profile-card">
        <div class="header-bg">
            <!-- Replace with your hosted logo URL -->
            <img src="logo.png" alt="Logo" class="logo">
        </div>
        
        <!-- Replace with your hosted portrait URL -->
        <img src="jamila.jpg" alt="Jamila Mayonin Mansaray" class="profile-img">
        
        <h1>Jamila Mayonin Mansaray</h1>
        <p class="title">Intern</p>
        
        <div class="bio">
            Dedicated and motivated intern with a passion for professional growth and contributing to impactful projects.
        </div>
        
        <a href="mailto:example@email.com" class="contact-btn">Get in Touch</a>
    </div>

</body>
</html>