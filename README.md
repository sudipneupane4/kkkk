# kkkk
<meta name="description" content="Sudip Web - A modern e-commerce website offering quality products at affordable prices.">
<img src="path/to/image1.jpg" alt="Stylish leather wallet - Product 1">
<button type="button" aria-label="Add Product Name 1 to cart">Add to Cart</button>
.product {
    border: 1px solid #ccc;
    padding: 10px;
    text-align: center;
    width: 250px;
}

#products {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

@media (max-width: 768px) {
    #products {
        flex-direction: column;
        align-items: center;
    }
}<section id="contact">
    <h2>Contact Us</h2>
    <form action="submit_form.php" method="post">
        <label for="name">Name:</label><p>&copy; <span id="year"></span> Sudip Neupane. All rights reserved.</p>
<script>
document.getElementById('year').textContent = new Date().getFullYear();
</script>

        <input type="text" id="name" name="name" required>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>

        <label for="message">Message:</label>
        <textarea id="message" name="message" required></textarea>

        <button type="submit">Send</button>
    </form>
</section>

