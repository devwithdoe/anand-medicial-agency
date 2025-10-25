<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anand Medical Agency</title>
    <style>
        /* Reset and basic styles */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background-color: #f4f8fb; color: #333; line-height: 1.6; }
        a { text-decoration: none; color: inherit; }

        /* Header */
        header { background-color: #007bff; color: white; padding: 20px 0; text-align: center; }
        header h1 { font-size: 2.5rem; margin-bottom: 5px; }
        header p { font-size: 1.1rem; }

        /* Navigation */
        nav { display: flex; justify-content: center; background-color: #0056b3; padding: 10px 0; }
        nav a { margin: 0 15px; color: white; font-weight: bold; }

        /* Hero section */
        .hero { text-align: center; padding: 50px 20px; background-color: #e6f0ff; }
        .hero h2 { font-size: 2rem; margin-bottom: 20px; }
        .hero p { font-size: 1.2rem; }

        /* Products section */
        .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 40px 20px; }
        .product-card { background-color: white; border-radius: 10px; padding: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); text-align: center; }
        .product-card img { max-width: 100%; height: 150px; object-fit: contain; margin-bottom: 10px; }
        .product-card h3 { font-size: 1.2rem; color: #007bff; margin-bottom: 10px; }
        .product-card p { font-size: 0.9rem; margin-bottom: 10px; }
        .product-card button { background-color: #007bff; color: white; border: none; padding: 10px 15px; border-radius: 5px; cursor: pointer; }
        .product-card button:hover { background-color: #0056b3; }

        /* Contact Section */
        .contact { background-color: #e6f0ff; padding: 40px 20px; text-align: center; }
        .contact h2 { margin-bottom: 20px; color: #007bff; }
        .contact form { max-width: 500px; margin: 0 auto; display: flex; flex-direction: column; }
        .contact input, .contact textarea { padding: 10px; margin-bottom: 15px; border-radius: 5px; border: 1px solid #ccc; }
        .contact button { background-color: #007bff; color: white; border: none; padding: 10px; border-radius: 5px; cursor: pointer; }
        .contact button:hover { background-color: #0056b3; }

        /* Testimonials */
        .testimonials { padding: 40px 20px; text-align: center; }
        .testimonial { background-color: white; padding: 20px; margin: 10px auto; border-radius: 10px; max-width: 500px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }

        /* Footer */
        footer { background-color: #0056b3; color: white; padding: 20px; text-align: center; margin-top: 20px; }

        /* Responsive */
        @media(max-width: 600px){
            .products { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>Anand Medical Agency</h1>
        <p>Near Chunnilal Mega Mart, Beside Sadar Hospital, Begusarai</p>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#products">Medicines</a>
        <a href="#contact">Contact</a>
        <a href="#testimonials">Testimonials</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <h2>Welcome to Anand Medical Agency</h2>
        <p>Your trusted online destination for genuine medicines delivered to your doorstep</p>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <!-- Sample product cards (repeat 15 times with different names/images) -->
        <div class="product-card">
            <img src="https://tiimg.tistatic.com/fp/2/007/943/500mg-paracetamol-tablets-984.jpg" alt="Paracetamol 500mg">
            <h3>Paracetamol 500mg</h3>
            <p>Relieves mild to moderate pain and fever. Take 1-2 tablets every 6 hours.</p>
            <button>Add to Cart</button>
        </div>

        <div class="product-card">
            <img src="https://c.ndtvimg.com/2025-10/7vqrdgi8_rajasthan-cough-syrup-deaths_625x300_01_October_25.jpg" alt="Cough Syrup">
            <h3>Dextromethorphan DM Syrup 100ml</h3>
            <p>For relief of dry cough. Adults: 10ml every 4-6 hours as needed.</p>
            <button>Add to Cart</button>
        </div>

        <div class="product-card">
            <img src="https://tiimg.tistatic.com/fp/1/008/090/amoxicillin-potassium-clavulanate-tablets-ip-625mg-10x10-tablets-blister-pack-919.jpg" alt="Amoxicillin 625mg">
            <h3>Amoxicillin + Clavulanate 625mg</h3>
            <p>Broad-spectrum antibiotic. Take as prescribed by your doctor.</p>
            <button>Add to Cart</button>
        </div>

        <!-- Add 12 more product cards (you can replace images/names later) -->
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 4">
            <h3>Medicine 4</h3>
            <p>Description of Medicine 4.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 5">
            <h3>Medicine 5</h3>
            <p>Description of Medicine 5.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 6">
            <h3>Medicine 6</h3>
            <p>Description of Medicine 6.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 7">
            <h3>Medicine 7</h3>
            <p>Description of Medicine 7.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 8">
            <h3>Medicine 8</h3>
            <p>Description of Medicine 8.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 9">
            <h3>Medicine 9</h3>
            <p>Description of Medicine 9.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 10">
            <h3>Medicine 10</h3>
            <p>Description of Medicine 10.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 11">
            <h3>Medicine 11</h3>
            <p>Description of Medicine 11.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 12">
            <h3>Medicine 12</h3>
            <p>Description of Medicine 12.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 13">
            <h3>Medicine 13</h3>
            <p>Description of Medicine 13.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 14">
            <h3>Medicine 14</h3>
            <p>Description of Medicine 14.</p>
            <button>Add to Cart</button>
        </div>
        <div class="product-card">
            <img src="https://via.placeholder.com/150" alt="Medicine 15">
            <h3>Medicine 15</h3>
            <p>Description of Medicine 15.</p>
            <button>Add to Cart</button>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2>Contact Us</h2>
        <form>
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea placeholder="Your Message / Prescription Request" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials" id="testimonials">
        <h2>What Our Customers Say</h2>
        <div class="testimonial">
            <p>"Fast delivery and genuine medicines. Highly recommended!"</p>
            <strong>- Ramesh K.</strong>
        </div>
        <div class="testimonial">
            <p>"Very convenient to order online. Customer support is excellent."</p>
            <strong>- Priya S.</strong>
        </div>
        <div class="testimonial">
            <p>"I always trust Anand Medical Agency for my family’s health needs."</p>
            <strong>- Anil M.</strong>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 Anand Medical Agency. All rights reserved.</p>
        <p>Terms & Conditions | Privacy Policy</p>
    </footer>

</body>
</html>
