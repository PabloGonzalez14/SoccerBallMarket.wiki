<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Buy soccer balls of different sizes, colors, and designs. Shipping to all of Mexico.">
    <title>Soccer Ball Market</title>

    <!-- Google Fonts for Modern Typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700&family=Roboto:wght@400&display=swap" rel="stylesheet">

    <style>
        body {
            font-family: "Roboto", sans-serif;
            margin: 0;
            padding: 0;
            background-color: #F5EAC9;
            scroll-behavior: smooth; /* Smooth scrolling for anchor links */
        }

        /* Carousel Styles */
        .carousel {
            position: relative;
            width: 100%;
            height: 300px;
            overflow: hidden;
        }

        .carousel-container {
            display: flex;
            animation: slide 20s infinite; /* Slideshow timing */
        }

        .carousel-container iframe {
            flex: 0 0 100%;
            height: 300px;
            pointer-events: none; /* Disable interaction */
        }

        @keyframes slide {
            0% { transform: translateX(0); }
            50% { transform: translateX(-100%); }
            100% { transform: translateX(0); }
        }

        header {
            color: #F5EAC9;
            text-align: center;
            padding: 20px;
            background-color: rgba(3, 7, 23, 0.8);
            font-family: 'Montserrat', sans-serif;
        }

        header h1 {
            font-size: 50px;
            margin: 0;
        }

        header p {
            margin: 0;
        }

        nav {
            display: flex;
            justify-content: center;
            background-color: #1A4D8F;
            padding: 10px;
            font-family: 'Montserrat', sans-serif;
            font-weight: bold;
        }

        nav a {
            color: #F5EAC9;
            padding: 14px 20px;
            text-decoration: none;
        }

        nav a:hover {
            background-color: #ddd;
            color: black;
        }

        section {
            padding: 40px;
            max-width: 1200px;
            margin: 0 auto;
        }

        #products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            background-color: #ffffff;
            padding: 20px;
            border-radius: 10px;
        }

        .product-card {
            text-align: center;
            background-color: #030717;
            color: #F5EAC9;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            padding: 15px;
        }

        .product-card img {
            width: 100%;
            max-height: 180px;
            object-fit: contain;
            border-radius: 10px;
            transition: all 0.3s ease; /* Smooth transition for image change */
        }

        .product-card button {
            background-color: #268E00;
            color: #fff;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }

        .product-card button:hover {
            background-color: #45a049;
        }

        footer {
            text-align: center;
            background-color: #030717;
            color: white;
            padding: 20px;
        }

        footer a {
            color: #F5EAC9;
            text-decoration: none;
        }

        footer a:hover {
            text-decoration: underline;
        }

        .back-to-top {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #268E00;
            color: white;
            padding: 15px 25px;
            font-size: 16px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .back-to-top:hover {
            background-color: #45a049;
        }
    </style>

    <script>
        // Function to handle mouse hover for the GIFs
        function startGif(img) {
            img.src = img.getAttribute('data-hover'); // Set the GIF as the src when mouse enters
        }

        function stopGif(img) {
            img.src = img.getAttribute('data-src'); // Set the static image as the src when mouse leaves
        }
    </script>
</head>
<body>
    <!-- Carousel for Videos -->
    <div class="carousel">
        <div class="carousel-container">
            <iframe
                src="https://www.youtube.com/embed/Cf8lv6liNVI?autoplay=1&mute=1&loop=1&playlist=Cf8lv6liNVI&controls=0&modestbranding=1&rel=0&showinfo=0"
                frameborder="0"
                allow="autoplay; encrypted-media"
                allowfullscreen>
            </iframe>
            <iframe
                src="https://www.youtube.com/embed/5Q_dQ8o9wgc?autoplay=1&mute=1&loop=1&playlist=5Q_dQ8o9wgc&controls=0&modestbranding=1&rel=0&showinfo=0"
                frameborder="0"
                allow="autoplay; encrypted-media"
                allowfullscreen>
            </iframe>
        </div>
    </div>

    <header>
        <h1>Soccer Ball Market</h1>
        <p>Buy soccer balls to your liking. Shipping to all of Mexico!</p>
    </header>

    <nav>
        <a href="#about-us">About Us</a>
        <a href="#products">Products</a>
        <a href="#faq">FAQ</a>
        <a href="#how-to-buy">How to Buy</a>
        <a href="#shipping">Shipping</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="about-us">
        <h2>About Us</h2>
        <p>At Soccer Ball Market, we specialize in offering customizable soccer balls. You can choose the color, design, and size of your ball, and we will take care of getting it to your home. Our mission is to provide high-quality products to all soccer fans in Mexico.</p>
    </section>

    <section id="products">
        <h2>Products</h2>
        <!-- Primer Producto -->
        <div class="product-card">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTmWeKmkaxUjvKtJhuJsbQi3bmcln0KqdeF0A&s" 
                 alt="FIFA World Cup 2022 Al-Rihla" 
                 class="ball-image" 
                 data-hover="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTmWeKmkaxUjvKtJhuJsbQi3bmcln0KqdeF0A&s" 
                 data-src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTmWeKmkaxUjvKtJhuJsbQi3bmcln0KqdeF0A&s"> <!-- Example rolling ball image -->
            <h3>FIFA World Cup 2022 Al-Rihla</h3>
            <p>Official ball of the 2022 FIFA World Cup. Ideal for professional matches.</p>
            <button>Buy Now</button>
        </div>

        <!-- Segundo Producto -->
        <div class="product-card">
            <img src="https://img.uefa.com/imgml/TP/players/1/2025/cutoff/250176450.webp" 
                 alt="Champions League 2024-25 Official Matchball">
            <h3>Champions League 2024-25 Official Matchball</h3>
            <p>Official ball of the UEFA Champions League 2024-25. Perfect for training and matches.</p>
            <button>Buy Now</button>
        </div>

        <!-- Tercer Producto (Lev Yashin) -->
        <div class="product-card">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPaT63Sz789nb7K652jb6GJmMtEhOi1H_oZg&s">
            <h3>Lev Yashin Signed Ball</h3>
            <p>A unique collectible signed by the legendary goalkeeper Lev Yashin.</p>
            <button>Buy Now</button>
        </div>

        <!-- Cuarto Producto con GIF (Jabulani) -->
        <div class="product-card">
            <img src="https://image.ceneostatic.pl/data/products/17141392/i-adidas-jabulani-replique-e42026.jpg" 
                 alt="Jabulani Ball"
                 data-src="https://image.ceneostatic.pl/data/products/17141392/i-adidas-jabulani-replique-e42026.jpg"
                 data-hover="https://i4.glitter-graphics.org/pub/2798/2798544cyggafdxwv.gif"
                 onmouseover="startGif(this)"
                 onmouseout="stopGif(this)">
            <h3>Jabulani Ball</h3>
            <p>Iconic soccer ball used in the 2010 FIFA World Cup.</p>
            <button>Buy Now</button>
        </div>

        <!-- Quinto Producto (Multicolor Ball) -->
        <div class="product-card">
            <img src="https://static.vecteezy.com/system/resources/thumbnails/025/278/474/small_2x/white-soccer-ball-png.png" alt="Multicolor Soccer Ball">
            <h3>Multicolor Soccer Ball</h3>
            <p>Vibrant and colorful ball for fun matches and training.</p>
            <button>Buy Now</button>
        </div>
    </section>

    <!-- FAQ, How to Buy, Shipping, and Contact Sections -->
    <section id="faq">
        <h2>FAQ (Frequently Asked Questions)</h2>
        <ul>
            <li><strong>Q: How do I buy a soccer ball?</strong><br>A: You can select your desired ball from our products section and click on "Buy Now" to complete your order.</li>
            <li><strong>Q: What is the delivery time?</strong><br>A: Delivery typically takes 3 to 7 business days depending on your location in Mexico.</li>
            <li><strong>Q: How can I track my order?</strong><br>A: Once your order is shipped, you will receive a tracking number via email.</li>
            <li><strong>Q: Do you offer custom designs?</strong><br>A: Yes, you can customize the color and design of your soccer ball. Just contact us for more details.</li>
        </ul>
    </section>

    <section id="how-to-buy">
        <h2>How to Buy</h2>
        <p>Simply select the product you want from our catalog and click the "Buy Now" button. You will be redirected to our secure checkout page where you can complete the payment process.</p>
    </section>

    <section id="shipping">
        <h2>Shipping</h2>
        <p>We offer shipping to all of Mexico. Deliveries are made through trusted courier services. The estimated delivery time is 3 to 7 business days after processing your order.</p>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>If you have any questions, feel free to reach out to us at <a href="mailto:support@soccerballmarket.com">support@soccerballmarket.com</a>.</p>
    </section>

    <footer>
        <p>&copy; 2025 Soccer Ball Market. All rights reserved.</p>
    </footer>

    <button class="back-to-top" onclick="window.scrollTo(0, 0)">Back to Top</button>
</body>
</html>
