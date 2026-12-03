Laundry Services Website - Assignment
This project contains the HTML and CSS files to build a responsive, single-screen Laundry Services landing page without using Flexbox, strictly utilizing `display: inline` / `inline-block` and Viewport units (`vh` / `vw`).
---
1. `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Laundry Services</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navbar Section -->
    <nav class="navbar">
        <div class="logo">Logo</div>
        
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#about">About Us</a></li>
            <li><a href="#contact">Contact Us</a></li>
        </ul>

        <div class="user-profile">Username</div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <!-- Left Div -->
        <div class="hero-left">
            <h1>
                Revitalize Your <br>
                Clothes with Expert <br>
                <span class="highlight">Laundry Services!</span>
            </h1>
            <p>
                From premium dry cleaning to swift wash and fold, we 
                deliver care and convenience. Schedule a pickup and 
                rediscover the freshness of your clothes today!
            </p>
            <button class="cta-btn">Book a service today!</button>
        </div>

        <!-- Right Div -->
        <div class="hero-right">
            <!-- 3D Washing Machine Illustration -->
            <img src="https://cdn3d.iconscout.com/3d/premium/thumb/washing-machine-3d-icon-download-in-png-blend-fbx-gltf-file-formats--laundry-wash-clothes-cleaning-housekeeping-pack-appliances-icons-5455220.png" alt="3D Washing Machine Illustration">
        </div>
    </section>

</body>
</html>
```
---
2. `style.css`
```css
/* Reset default browser spacing */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Prevent scrolling and lock to viewport height */
body {
    height: 100vh;
    width: 100vw;
    overflow: hidden;
    background-color: #ffffff;
}

/* ================= NAVBAR ================= */
.navbar {
    height: 12vh;
    width: 100vw;
    padding: 0 6vw;
    line-height: 12vh; /* Vertically centers inline elements */
    border-bottom: 1px solid #f0f4f8;
    white-space: nowrap;
}

.logo {
    display: inline-block;
    width: 20%;
    font-size: 1.5rem;
    font-weight: 700;
    color: #334155;
    vertical-align: middle;
}

.nav-links {
    display: inline-block;
    width: 58%;
    text-align: center;
    list-style: none;
    vertical-align: middle;
}

.nav-links li {
    display: inline; /* Strictly using display: inline as requested */
    margin: 0 18px;
}

.nav-links a {
    text-decoration: none;
    color: #64748b;
    font-size: 0.95rem;
    font-weight: 500;
    transition: color 0.2s ease;
}

.nav-links a:hover {
    color: #0ea5e9;
}

.user-profile {
    width: auto;
    float: right;
    margin-top: 3vh;
    line-height: normal;
    background-color: #e0f2fe;
    color: #0ea5e9;
    padding: 10px 20px;
    border-radius: 10px;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
}

/* ================= HERO SECTION ================= */
.hero {
    height: 88vh; /* Remaining viewport height (12vh + 88vh = 100vh) */
    width: 100vw;
    padding: 0 8vw;
    font-size: 0; /* Removes default inline-block whitespace gap between divs */
}

/* Left Side Content */
.hero-left {
    display: inline-block;
    width: 52%;
    vertical-align: middle;
    font-size: 16px; /* Reset font size */
    padding-right: 2vw;
    margin-top: 12vh;
}

.hero-left h1 {
    font-size: 3.1rem;
    line-height: 1.2;
    color: #3f4a59;
    font-weight: 700;
    margin-bottom: 2.5vh;
}

.hero-left .highlight {
    color: #0ea5e9;
}

.hero-left p {
    font-size: 1rem;
    line-height: 1.6;
    color: #8a94a6;
    margin-bottom: 4vh;
    max-width: 90%;
}

.cta-btn {
    background-color: #0ea5e9;
    color: #ffffff;
    border: none;
    padding: 18px 34px;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 14px;
    cursor: pointer;
    box-shadow: 0 8px 20px rgba(14, 165, 233, 0.25);
    transition: background-color 0.2s ease, transform 0.1s ease;
}

.cta-btn:hover {
    background-color: #0284c7;
    transform: translateY(-2px);
}

/* Right Side Image */
.hero-right {
    display: inline-block;
    width: 48%;
    vertical-align: middle;
    text-align: center;
    font-size: 16px;
    margin-top: 8vh;
}

.hero-right img {
    max-width: 85%;
    max-height: 68vh;
    object-fit: contain;
}
```
---
Key Techniques Used
No Flexbox: The navbar uses `display: inline` on the `<li>` menu items and `display: inline-block` + `float: right` to position the logo, links, and username badge horizontally.
Two-Column Hero without Flex: Both `.hero-left` and `.hero-right` use `display: inline-block` with percentage widths (`52%` and `48%`) and `font-size: 0` on the parent `.hero` container to prevent inline spacing from wrapping the second `div` onto a new line.
Viewport Units (`100vh`): The navbar takes `12vh` and the hero section takes `88vh` (totaling `100vh`), ensuring the entire layout fits on a single screen without vertical scrolling.
