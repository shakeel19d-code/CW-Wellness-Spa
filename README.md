# CW-Wellness-Spa
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CW Wellness Spa</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f8f8f5;
    color:#333;
}

.hero{
    text-align:center;
    padding:80px 20px;
    background:#ffffff;
}

.logo{
    font-size:4rem;
    font-weight:bold;
    color:#22313f;
}

.logo span{
    color:#a8b9b0;
}

.tagline{
    margin-top:20px;
    font-size:1.5rem;
}

.treatments{
    background:#c7d7d0;
    padding:20px;
    text-align:center;
}

.treatments h2{
    color:white;
    font-size:2rem;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:50px 20px;
    max-width:1200px;
    margin:auto;
}

.card{
    background:white;
    padding:30px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
    text-align:center;
}

.card h3{
    margin-bottom:10px;
    color:#22313f;
}

.location{
    background:white;
    text-align:center;
    padding:60px 20px;
}

.location h2{
    margin-bottom:20px;
}

.footer{
    background:#c7d7d0;
    color:white;
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<section class="hero">
    <div class="logo">CW <span>Wellness Spa</span></div>
    <p class="tagline">
        Relax, Refresh & Rediscover Your Natural Glow
    </p>
</section>

<section class="treatments">
    <h2>Treatment Menu</h2>
</section>

<section class="services">

    <div class="card">
        <h3>Facial Treatments</h3>
        <p>Revitalize and rejuvenate your skin.</p>
    </div>

    <div class="card">
        <h3>Body Treatments</h3>
        <p>Sculpt, firm and restore your body.</p>
    </div>

    <div class="card">
        <h3>Wellness Treatments</h3>
        <p>Balance, relax and unwind.</p>
    </div>

    <div class="card">
        <h3>Aesthetic Treatments</h3>
        <p>Enhance your natural beauty.</p>
    </div>

</section>

<section class="location">
    <h2>Your wellness journey starts here</h2>
    <p>
        📍 4 Parklane Medical Suites<br>
        Century City
    </p>
</section>

<footer class="footer">
    © 2026 CW Wellness Spa
</footer>

</body>
</html>
.booking{
    background:#ffffff;
    padding:60px 20px;
    text-align:center;
}

.booking h2{
    margin-bottom:20px;
    color:#22313f;
}

.booking form{
    max-width:500px;
    margin:auto;
    display:flex;
    flex-direction:column;
    gap:15px;
}

.booking input,
.booking select,
.booking textarea{
    padding:12px;
    border:1px solid #ccc;
    border-radius:6px;
    font-size:1rem;
}

.booking button{
    background:#22313f;
    color:white;
    padding:12px;
    border:none;
    border-radius:6px;
    cursor:pointer;
    font-size:1rem;
}

.booking button:hover{
    background:#a8b9b0;
    color:#000;
}
<section class="booking">
    <h2>Book an Appointment</h2>

    <form action="https://formspree.io/f/xwpkqvld" method="POST">

        <input type="text" name="name" placeholder="Full Name" required>

        <input type="tel" name="phone" placeholder="Phone Number" required>

        <input type="email" name="email" placeholder="Email Address" required>

        <select name="treatment" required>
            <option value="">Select Treatment</option>
            <option value="Facial Treatments">Facial Treatments</option>
            <option value="Body Treatments">Body Treatments</option>
            <option value="Wellness Treatments">Wellness Treatments</option>
            <option value="Aesthetic Treatments">Aesthetic Treatments</option>
        </select>

        <input type="date" name="date" required>

        <textarea name="message" placeholder="Extra notes (optional)"></textarea>

        <button type="submit">Book Appointment</button>

    </form>
</section>
