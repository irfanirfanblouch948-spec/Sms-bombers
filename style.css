<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Your Account - Location Share</title>
    <style>
        /* Google Fonts - Montserrat */
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap');

        /* --- Basic Setup --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Montserrat', sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            padding: 20px;
        }

        /* --- Main Form Container --- */
        .form-wrapper {
            width: 420px;
            background-color: #1a2930;
            border-radius: 16px;
            padding: 40px 50px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.1);
            text-align: center;
        }

        /* --- Header --- */
        .form-header h1 {
            color: #f4f4f4;
            font-size: 28px;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .form-header p {
            color: #a0a0a0;
            font-size: 14px;
            margin-bottom: 30px;
        }

        /* --- Form Elements --- */
        .form-group {
            position: relative;
            margin-bottom: 25px;
        }

        .form-input {
            width: 100%;
            padding: 14px 20px 14px 45px;
            background-color: #263841;
            border: 1px solid #3a4c55;
            border-radius: 10px;
            color: #ffffff;
            font-size: 16px;
            transition: border-color 0.3s, box-shadow 0.3s;
        }

        .form-input:focus {
            outline: none;
            border-color: #00a8e8;
            box-shadow: 0 0 15px rgba(0, 168, 232, 0.25);
        }

        .form-input::placeholder {
            color: #788a96;
        }

        /* --- Icons inside input fields --- */
        .input-icon {
            position: absolute;
            top: 50%;
            left: 15px;
            transform: translateY(-50%);
            color: #788a96;
            transition: color 0.3s;
        }

        .form-input:focus + .input-icon {
            color: #00a8e8;
        }

        /* --- Submit Button --- */
        .submit-btn {
            width: 100%;
            padding: 15px;
            background: #00a8e8;
            border: none;
            border-radius: 10px;
            color: #ffffff;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
            margin-top: 10px;
        }

        .submit-btn:hover {
            background-color: #0090c7;
            transform: translateY(-3px);
        }

        /* --- Login Link --- */
        .login-link {
            margin-top: 25px;
            color: #a0a0a0;
            font-size: 14px;
        }

        .login-link a {
            color: #00a8e8;
            text-decoration: none;
            font-weight: 600;
        }

        .login-link a:hover {
            text-decoration: underline;
        }

        /* --- Error Popup (Top Position) --- */
        .popup {
            position: fixed;
            top: -100px; /* Start off-screen (ooper) */
            left: 50%;
            transform: translateX(-50%);
            background-color: #e74c3c; /* Red for errors */
            color: white;
            padding: 12px 25px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            transition: top 0.5s ease-in-out; /* 'bottom' ki jagah 'top' */
            z-index: 1000;
            font-size: 15px;
            font-weight: 500;
        }

        .popup.show {
            top: 20px; /* Ooper se 20px neeche slide ho kar aayega */
        }
    </style>
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>

    <div class="form-wrapper">
        <div class="form-header">
            <h1>Create Account</h1>
            <p>Join our community and start sharing!</p>
        </div>

        <form action="index.php" method="POST">
            <!-- Username -->
            <div class="form-group">
                <input type="text" name="username" class="form-input" placeholder="Username" required>
                <i class="input-icon fas fa-user"></i>
            </div>

            <!-- Email -->
            <div class="form-group">
                <input type="email" name="email" class="form-input" placeholder="Email Address" required>
                <i class="input-icon fas fa-envelope"></i>
            </div>

            <!-- Password -->
            <div class="form-group">
                <input type="password" name="password" class="form-input" placeholder="Password" required>
                <i class="input-icon fas fa-lock"></i>
            </div>

            <!-- Confirm Password -->
            <div class="form-group">
                <input type="password" name="confirm_password" class="form-input" placeholder="Confirm Password" required>
                <i class="input-icon fas fa-check-circle"></i>
            </div>

            <button type="submit" class="submit-btn">Register</button>
        </form>

        <div class="login-link">
            <p>Already have an account? <a href="login.php">Login Now</a></p>
        </div>
    </div>

    <!-- Error Popup Element -->
    <div id="error-popup" class="popup"></div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Function to show popup
            function showPopup(message, type = 'error') {
                const popup = document.getElementById('error-popup');
                popup.textContent = message;
                
                // Aap chahein to success message ke liye color badal sakte hain
                if (type === 'success') {
                    popup.style.backgroundColor = '#2ecc71'; // Green for success
                } else {
                    popup.style.backgroundColor = '#e74c3c'; // Red for error
                }

                popup.classList.add('show');

                // Hide popup after 3 seconds
                setTimeout(() => {
                    popup.classList.remove('show');
                }, 3000);
            }

            // PHP se aane wale error message ko check karein
                    });
    </script>

</body>
<!DOCTYPE html>
<html lang="ur">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        /* Styles for the overlay and popup */
        #ad-overlay {
            position: fixed; /* پوری اسکرین پر پھیل جائے */
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.6); /* پس منظر کو دھندلا کرنے کے لیے */
            display: flex; /* مواد کو درمیان میں لانے کے لیے */
            justify-content: center;
            align-items: center;
            z-index: 1000; /* سب سے اوپر نظر آئے */
        }

        .ad-container {
            font-family: Arial, sans-serif;
            background-color: #ffffff;
            border-radius: 12px;
            padding: 25px;
            width: 90%;
            max-width: 400px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            position: relative;
            animation: fadeIn 0.5s ease-in-out; /* خوبصورت اینیمیشن */
        }

        /* Animation for popup */
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .ad-header {
            font-size: 18px;
            color: #333;
            margin-bottom: 20px;
        }

        .ad-button {
            display: block;
            width: 100%;
            padding: 12px;
            margin-bottom: 12px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            color: white;
            text-decoration: none;
            cursor: pointer;
            transition: transform 0.2s ease;
        }

        .ad-button:hover {
            transform: scale(1.03); /* بٹن پر ہوور اثر */
        }

        .developer-btn {
            background-color: #25D366; /* WhatsApp Green */
        }

        .techgod-btn {
            background-color: #128C7E; /* Darker WhatsApp Green */
        }

        /* Close button style */
        #close-ad-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: #e0e0e0;
            color: #555;
            border: none;
            border-radius: 50%;
            width: 30px;
            height: 30px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            line-height: 30px; /* حرف کو درمیان میں لانے کے لیے */
        }
        #close-ad-btn:hover {
            background: #d1d1d1;
        }

    </style>
</head>
<body>

    <!-- Ad Overlay and Container -->
    <div id="ad-overlay">
        <div class="ad-container">
            <!-- Close Button -->
            <button id="close-ad-btn" onclick="closeAd()">×</button>

            <!-- Ad Content -->
            <p class="ad-header">This tool is created by <strong>Ahmad</strong> and CrackFather. Join our community!</p>

            <a href="https://chat.whatsapp.com/FuqfcowFXnmJDMOM4S6ObL?mode=ems_copy_t" target="_blank" class="ad-button developer-btn">
                Developer Channel
            </a>
            
             <a href="https://whatsapp.com/channel/0029Vb6WoPuBfxnzXji91c2c" target="_blank" class="ad-button developer-btn">
                CrackFather Channel
            </a>

            <a href="https://whatsapp.com/channel/0029Va9Ufzi8kyyEnEHvOm1h" target="_blank" class="ad-button techgod-btn">
                TechGod Channel
            </a>
        </div>
    </div>

    <script>
        // JavaScript function to close the ad
        function closeAd() {
            var adOverlay = document.getElementById('ad-overlay');
            if (adOverlay) {
                adOverlay.style.display = 'none';
            }
        }
    </script>

</body>
</html>
</html>
