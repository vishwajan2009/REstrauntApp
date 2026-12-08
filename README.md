# Ex.05 Complex Problem: Restaurant Website
## Date:08/12/26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
contact.css
/* General Settings */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f4f9;
}

/* Navbar link colour (light background) */

.navbar ul li a {
    color: #25136b;
}

.navbar ul li a:hover {
    color: #ff8000;
}

/* Contact Section */

.contact-section {
    min-height: 650px;
    padding: 45px 20px;
    background: linear-gradient(135deg, #f4f4f9, #e3e5f5);
}

/* Heading */

.contact-heading {
    text-align: center;
    margin-bottom: 35px;
}

.contact-heading h1 {
    color: #25136b;
    font-size: 36px;
    margin-bottom: 12px;
}

.contact-heading p {
    color: #666;
    font-size: 16px;
}

/* Main Container */

.contact-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    max-width: 950px;
    margin: auto;
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 8px 25px rgba(0,0,0,0.12);
}

/* Contact Form */

.contact-form {
    width: 60%;
    padding: 35px;
}

.contact-form h2 {
    color: #25136b;
    margin-bottom: 25px;
}

.contact-form form {
    display: flex;
    flex-direction: column;
}

.contact-form label {
    font-weight: bold;
    margin-bottom: 8px;
    color: #333;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    padding: 13px;
    margin-bottom: 18px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 14px;
    font-family: Arial, sans-serif;
    outline: none;
}

.contact-form input:focus,
.contact-form textarea:focus {
    border-color: #ff8000;
}

/* Submit Button */

.contact-form button {
    background: #ff8000;
    color: white;
    padding: 14px;
    border: none;
    border-radius: 7px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

.contact-form button:hover {
    background: #e66b00;
}

/* Contact Information */

.contact-info {
    width: 40%;
    padding: 40px 30px;
    background: #25136b;
    color: white;
}

.contact-info h2 {
    font-size: 25px;
    margin-bottom: 20px;
}

.contact-info > p {
    color: #ddd;
    line-height: 1.6;
    margin-bottom: 25px;
}

.info-item {
    margin-bottom: 25px;
}

.info-item h3 {
    color: #ff9d35;
    margin-bottom:

contact.html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - VirtuTech Solutions</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="contact.css">
</head>

<body>

<header class="navbar">

    <h1 class="logo">
        VirtuTech<br>Solutions
    </h1>

    <ul>
        <li><a href="home.html">HOME</a></li>
        <li><a href="people.html">PEOPLE</a></li>
        <li><a href="product.html">PRODUCTS</a></li>
        <li><a href="contact.html">CONTACT</a></li>
    </ul>

    <div class="search">
        <input type="text" placeholder="Enter To Search">
        <button>Search</button>
    </div>

</header>

<section class="contact-section">

    <div class="contact-heading">
        <h1>Contact Us</h1>
        <p>We'd love to hear from you! Send us a message.</p>
    </div>

    <div class="contact-container">

        <!-- Contact Form -->

        <div class="contact-form">

            <h2>Send Us a Message</h2>

            <form>

                <label>Your Name</label>
                <input type="text" placeholder="Enter your name" required>

                <label>Your Email</label>
                <input type="email" placeholder="Enter your email" required>

                <label>Subject</label>
                <input type="text" placeholder="Enter subject">

                <label>Your Message</label>
                <textarea rows="5" placeholder="Write your message" required></textarea>

                <button type="submit">Send Message</button>

            </form>

        </div>

        <!-- Contact Information -->

        <div class="contact-info">

            <h2>Contact Information</h2>

            <p>Have questions? Get in touch with us.</p>

            <div class="info-item">
                <h3>Address</h3>
                <p>123 Main Street, Tiruvallur, Chennai</p>
            </div>

            <div class="info-item">
                <h3>Email</h3>
                <p>virtutech@gmail.com</p>
            </div>

            <div class="info-item">
                <h3>Phone</h3>
                <p>044-0804</p>
            </div>

            <div class="info-item">
                <h3>Working Hours</h3>
                <p>Monday - Saturday</p>
                <p>9:00 AM - 6:00 PM</p>
            </div>

        </div>

    </div>

</section>

<footer>
    Designed and Developed by VISHWA.K 2026
</footer>

</body>
</html>

home.html
<!DOCTYPE html>
<html>
<head>
    <title>Home - VirtuTech Solutions</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="style.css">
</head>

<body>

<header class="navbar">

    <h1 class="logo">
        VirtuTech<br>Solutions
    </h1>

    <ul>
        <li><a href="home.html">HOME</a></li>
        <li><a href="people.html">PEOPLE</a></li>
        <li><a href="product.html">PRODUCTS</a></li>
        <li><a href="contact.html">CONTACT</a></li>
    </ul>

    <div class="search">
        <input type="text" placeholder="Enter To Search">
        <button>Search</button>
    </div>

</header>

<section class="main">

    <div class="content">
        <h1>Welcome to <span>VirtuTech</span> Solutions</h1>
        <p>
            We provide powerful software solutions that turn ideas into
            innovation. From design and analytics to engineering and
            productivity, we deliver the right tools for a smarter future.
        </p>
        <button class="join" onclick="location.href='product.html'">Explore Products</button>
    </div>

    <div class="login">
        <h2>Login</h2>
        <form>
            <input type="text" placeholder="Username" required>
            <input type="password" placeholder="Password" required>
            <button type="submit">Login</button>
        </form>
    </div>

</section>

<footer>
    Designed and Developed by VISHWA.K 2026
</footer>

</body>
</html>

people.css
/* General settings */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #e8eaf6;
}

/* Navbar link colour (light background) */

.navbar ul li a {
    color: #25136b;
}

.navbar ul li a:hover {
    color: #ff8000;
}

/* Main people section */

.people-section {
    min-height: 650px;
    padding: 55px 30px;
    text-align: center;
    background: linear-gradient(135deg, #e8eaf6, #fce4ec);
}

.people-section h1 {
    font-size: 36px;
    color: #25136b;
    margin-bottom: 12px;
}

.subtitle {
    font-size: 17px;
    color: #555;
    margin-bottom: 55px;
}

/* Horizontal profile layout */

.people-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 25px;
    max-width: 1250px;
    margin: auto;
}

/* Individual profile card */

.person {
    width: 175px;
    padding: 22px 12px;
    background: white;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 5px 18px rgba(0,0,0,0.12);
    transition: transform 0.3s, box-shadow 0.3s;
}

/* Profile image */

.person img {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #6c63ff;
    margin-bottom: 15px;
}

/* Name */

.person h3 {
    font-size: 17px;
    color: #25136b;
    margin-bottom: 10px;
}

/* Designation */

.person p {
    font-size: 14px;
    color: #666;
}

/* Hover effect */

.person:hover {
    transform: translateY(-10px);
    box-shadow: 0 12px 25px rgba(0,0,0,0.2);
}

/* Footer */

footer {
    background: #ff8000;
    color: white;
    text-align: center;
    padding: 12px;
    width: 100%;
    position: static;
}

/* Responsive design */

@media(max-width: 700px) {

    .people-container {
        gap: 20px;
    }

    .person {
        width: 155px;
    }

    .person img {
        width: 125px;
        height: 125px;
    }

    .people-section h1 {
        font-size: 28px;
    }

}

people.html
<!DOCTYPE html>
<html>
<head>
    <title>Our People - VirtuTech Solutions</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="people.css">
</head>

<body>

<header class="navbar">

    <h1 class="logo">
        VirtuTech<br>Solutions
    </h1>

    <ul>
        <li><a href="home.html">HOME</a></li>
        <li><a href="people.html">PEOPLE</a></li>
        <li><a href="product.html">PRODUCTS</a></li>
        <li><a href="contact.html">CONTACT</a></li>
    </ul>

    <div class="search">
        <input type="text" placeholder="Enter To Search">
        <button>Search</button>
    </div>

</header>

<section class="people-section">

    <h1>Meet Our Team</h1>
    <p class="subtitle">The talented people behind VirtuTech Solutions</p>

    <div class="people-container">

        <div class="person">
            <img src="person1.png" alt="Selvakumar">
            <h3>Selvakumar</h3>
            <p>CEO</p>
        </div>

        <div class="person">
            <img src="person2.png" alt="Sachein">
            <h3>Sachein</h3>
            <p>CEO, Co-Founder</p>
        </div>

        <div class="person">
            <img src="person3.png" alt="Vijaykumar">
            <h3>Vijaykumar</h3>
            <p>CTO, Co-Founder</p>
        </div>

        <div class="person">
            <img src="person4.png" alt="Vetrimaran">
            <h3>Vetrimaran</h3>
            <p>Director</p>
        </div>

        <div class="person">
            <img src="person5.png" alt="Vijay">
            <h3>Vijay</h3>
            <p>Asst. Director</p>
        </div>

        <div class="person">
            <img src="person6.png" alt="Saravanavelu">
            <h3>Saravanavelu</h3>
            <p>Dy. Director</p>
        </div>

    </div>

</section>

<footer>
    Designed and Developed by VISHWA.K 2026
</footer>

</body>
</html>

product.html
<!DOCTYPE html>
<html>
<head>
    <title>Our Products | VirtuTech Solutions</title>
    <link rel="stylesheet" href="style.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f7fc;
            color: #17233c;
        }

        /* Navigation Bar */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 18px 6%;
            background: #101d38;
            flex-wrap: wrap;
            gap: 15px;
            height: auto;
        }

        .logo {
            color: #ffffff;
            font-size: 25px;
            line-height: 1.1;
        }

        .navbar ul {
            display: flex;
            list-style: none;
            gap: 28px;
        }

        .navbar ul li a {
            text-decoration: none;
            color: white;
            font-size: 14px;
            font-weight: bold;
            transition: 0.3s;
        }

        .navbar ul li a:hover {
            color: #42d9ff;
        }

        .search {
            display: flex;
        }

        .search input {
            padding: 10px;
            border: none;
            border-radius: 5px 0 0 5px;
            outline: none;
            width: 150px;
        }

        .search button {
            padding: 10px 15px;
            background: #00bcd4;
            border: none;
            color: white;
            border-radius: 0 5px 5px 0;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            text-align: center;
            padding: 75px 20px;
            background: linear-gradient(120deg, #101d38, #174b80, #087e9e);
            color: white;
        }

        .hero h1 {
            font-size: 43px;
            margin-bottom: 18px;
        }

        .hero h1 span {
            color: #42d9ff;
        }

        .hero p {
            font-size: 17px;
            color: #dcecff;
            line-height: 1.7;
        }

        .hero button {
            margin-top: 25px;
            padding: 13px 28px;
            border: none;
            border-radius: 25px;
            background: #42d9ff;
            color: #10223d;
            font-weight: bold;
            cursor: pointer;
        }

        /* Products Section */
        .products {
            padding: 65px 7%;
        }

        .section-heading {
            text-align: center;
            margin-bottom: 45px;
        }

        .section-heading h2 {
            font-size: 32px;
            color: #142747;
            margin-bottom: 12px;
        }

        .section-heading p {
            color: #68758a;
            font-size: 16px;
        }

        .product-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 28px;
        }

        /* Product Cards */
        .product {
            background: white;
            padding: 30px 22px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.07);
            transition: 0.35s;
            border: 1px solid #e8edf5;
        }

        .product:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.13);
            border-color: #42d9ff;
        }

        .product-icon {
            width: 75px;
            height: 75px;
            margin: 0 auto 20px;
            border-radius: 18px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 23px;
            font-weight: bold;
            color: white;
        }

        .product h2 {
            font-size: 21px;
            margin-bottom: 12px;
            color: #172b4d;
        }

        .product p {
            color: #778399;
            line-height: 1.6;
            font-size: 14px;
        }

        .product button {
            margin-top: 20px;
            padding: 10px 20px;
            background: #142d50;
            color: white;
            border: none;
            border-radius: 20px;
            cursor: pointer;
            transition: 0.3s;
        }

        .product button:hover {
            background: #00aeca;
        }

        /* Individual Colors */
        .adobe { background: #e52b50; }
        .office { background: #e66b38; }
        .sas { background: #0879bb; }
        .maple { background: #278a9c; }
        .solid { background: #df4b45; }
        .autocad { background: #bb2424; }
        .pycharm { background: #258c65; }
        .jaws { background: #2375be; }
        .finale { background: #22a5a5; }
        .matlab { background: #db463b; }

        /* Bottom Banner */
        .bottom-banner {
            margin: 20px 7% 65px;
            padding: 40px 20px;
            text-align: center;
            background: #142d50;
            color: white;
            border-radius: 15px;
        }

        .bottom-banner h2 {
            margin-bottom: 12px;
        }

        .bottom-banner p {
            color: #d4e2f5;
            line-height: 1.6;
        }

        /* Footer */
        footer {
            background: #101d38;
            color: white;
            text-align: center;
            padding: 22px;
            font-size: 14px;
            position: static;
        }

        /* Responsive Design */
        @media (max-width: 900px) {
            .product-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 600px) {
            .navbar {
                flex-direction: column;
            }

            .navbar ul {
                flex-wrap: wrap;
                justify-content: center;
                gap: 15px;
            }

            .hero h1 {
                font-size: 30px;
            }

            .product-container {
                grid-template-columns: 1fr;
            }
        }

    </style>
</head>

<body>

<header class="navbar">

    <h1 class="logo">
        VirtuTech<br>Solutions
    </h1>

    <ul>
        <li><a href="home.html">HOME</a></li>
        <li><a href="people.html">PEOPLE</a></li>
        <li><a href="product.html">PRODUCTS</a></li>
        <li><a href="contact.html">CONTACT</a></li>
    </ul>

    <div class="search">
        <input type="text" placeholder="Search products">
        <button>Search</button>
    </div>

</header>

<!-- Hero Section -->
<section class="hero">

    <h1>Explore Our <span>Products</span></h1>

    <p>
        Discover powerful software solutions designed to
        transform ideas into innovation.<br>
        Technology that makes your work smarter, faster and better.
    </p>

    <button onclick="document.getElementById('product-list').scrollIntoView({behavior:'smooth'})">
        Explore Products ↓
    </button>

</section>

<!-- Products Section -->
<section class="products" id="product-list">

    <div class="section-heading">
        <h2>Our Software Collection</h2>
        <p>Discover the tools that power creativity, productivity and innovation.</p>
    </div>

    <div class="product-container">

        <div class="product">
            <div class="product-icon adobe">Ps</div>
            <h2>Adobe Creative Cloud</h2>
            <p>Photoshop, Illustrator and creative tools for professional design and digital creativity.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon office">MS</div>
            <h2>Microsoft Office</h2>
            <p>Word, PowerPoint and Excel to improve productivity and simplify everyday tasks.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon sas">SAS</div>
            <h2>SAS Analytics</h2>
            <p>Advanced statistical analysis and data management for smarter decisions.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon maple">M</div>
            <h2>Maple</h2>
            <p>Powerful mathematical software for calculations, visualization and problem solving.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon solid">3D</div>
            <h2>SolidWorks</h2>
            <p>Professional 3D CAD software for product design, modelling and engineering.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon autocad">AC</div>
            <h2>AutoCAD</h2>
            <p>Computer-aided design software for creating accurate 2D drawings and 3D models.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon pycharm">PC</div>
            <h2>JetBrains PyCharm</h2>
            <p>A powerful Python IDE for coding, debugging and software development.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon jaws">J</div>
            <h2>JAWS Screen Reader</h2>
            <p>Assistive technology that helps visually impaired users access digital content.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon finale">F</div>
            <h2>Finale</h2>
            <p>Music notation software for composing, arranging and creating musical scores.</p>
            <button>Learn More</button>
        </div>

        <div class="product">
            <div class="product-icon matlab">M</div>
            <h2>MATLAB</h2>
            <p>Programming and numerical computing software for engineering and scientific applications.</p>
            <button>Learn More</button>
        </div>

    </div>

</section>

<!-- Bottom Banner -->
<section class="bottom-banner">

    <h2>Technology Meets Innovation</h2>

    <p>
        Empowering businesses and individuals with the right
        digital tools to build a smarter future.
    </p>

</section>

<footer>
    Designed and Developed by VISHWA.K 2026 
</footer>

</body>
</html>

style.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(
        to bottom,
        #e99085 50%,
        #bba8ba 50%
    );
    min-height: 100vh;
}

/* Navigation bar */

.navbar {
    width: 100%;
    height: 120px;
    display: flex;
    justify-content: space-around;
    align-items: center;
}

.logo {
    color: #3510a0;
    font-size: 30px;
    font-weight: bold;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 45px;
}

.navbar ul li a {
    color: white;
    text-decoration: none;
    font-size: 15px;
    font-weight: bold;
}

.navbar ul li a:hover {
    color: #ff8000;
}

/* Search bar */

.search {
    display: flex;
}

.search input {
    padding: 12px;
    border: 2px solid #ff8000;
    background: transparent;
}

.search button {
    padding: 12px 25px;
    background: #ff8000;
    color: white;
    border: none;
    cursor: pointer;
}

/* Home page */

.main {
    display: flex;
    justify-content: space-around;
    align-items: center;
    min-height: 650px;
    padding: 30px;
}

.content {
    color: white;
    max-width: 600px;
}

.content h1 {
    font-size: 45px;
    line-height: 1.5;
}

.content span {
    color: #ff8000;
}

.content p {
    font-size: 16px;
    line-height: 1.8;
}

.join {
    background: #ff8000;
    padding: 13px 40px;
    border: none;
    border-radius: 10px;
    margin-top: 25px;
    cursor: pointer;
}

/* Login form */

.login {
    background: #231b1b;
    width: 290px;
    padding: 25px;
    border-radius: 12px;
    color: white;
}

.login h2 {
    background: white;
    color: #ff8000;
    text-align: center;
    padding: 10px;
    border-radius: 10px;
    margin-bottom: 25px;
}

.login input {
    width: 100%;
    padding: 12px;
    margin: 15px 0;
    background: transparent;
    color: white;
    border: none;
    border-bottom: 2px solid #ff8000;
}

.login button {
    width: 100%;
    padding: 12px;
    background: #ff8000;
    border: none;
    border-radius: 10px;
    margin-top: 15px;
    font-size: 17px;
    cursor: pointer;
}

/* Product page */

.products {
    background: white;
    width: 780px;
    margin: 40px auto;
    padding: 15px;
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 15px;
}

.product {
    border: 2px solid black;
    text-align: center;
    background: white;
    min-height: 250px;
}

.product h2 {
    font-size: 18px;
    margin: 20px 3px 10px;
}

.product p {
    font-size: 15px;
    padding: 5px;
}

/* Footer */

footer {
    background: red;
    color: white;
    text-align: center;
    padding: 8px;
    width: 100%;
    position: fixed;
    bottom: 0;
}

/* Responsive */

@media(max-width: 800px) {
    .navbar {
        height: auto;
        flex-direction: column;
        gap: 20px;
        padding: 20px;
    }

    .navbar ul {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }

    .main {
        flex-direction: column;
        gap: 40px;
    }

    .products {
        width: 95%;
        grid-template-columns: repeat(2, 1fr);
    }

    footer {
        position: static;
    }
}
```
## OUTPUT:
![alt text](<Screenshot (13).png>)
![alt text](<Screenshot (14).png>)
![alt text](<Screenshot (15).png>)
![alt text](<Screenshot (16).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.

