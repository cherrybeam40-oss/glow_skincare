# glow_skincare
A skin care business website template. 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Glow Skincare</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: #fff;
      color: #333;
    }

    header {
      height: 100vh;
      background: linear-gradient(to right, #fbc2eb, #a6c1ee);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: white;
    }

    header h1 {
      font-size: 3rem;
    }

    header p {
      margin: 10px 0;
      font-size: 1.2rem;
    }

    .btn {
      margin-top: 15px;
      padding: 10px 20px;
      background: white;
      color: #333;
      border: none;
      border-radius: 20px;
      cursor: pointer;
      transition: 0.3s;
    }

    .btn:hover {
      background: #333;
      color: white;
    }

    section {
      padding: 50px 20px;
      text-align: center;
    }

    .services {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
    }

    .card {
      background: #f9f9f9;
      padding: 20px;
      width: 250px;
      border-radius: 10px;
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    footer {
      background: #333;
      color: white;
      padding: 20px;
    }
  </style>
</head>

<body>

  <header>
    <h1>Glow Skincare</h1>
    <p>Clear skin starts here</p>
    <button class="btn">Book Now</button>
  </header>

  <section>
    <h2>About Us</h2>
    <p>We provide affordable skincare products that help you achieve healthy, glowing skin.</p>
  </section>

  <section>
    <h2>Our Services</h2>
    <div class="services">
      <div class="card">
        <h3>Acne Treatment</h3>
        <p>Effective solutions for clear skin.</p>
      </div>
      <div class="card">
        <h3>Brightening</h3>
        <p>Glow-enhancing skincare products.</p>
      </div>
      <div class="card">
        <h3>Consultation</h3>
        <p>Personalized skincare advice.</p>
      </div>
    </div>
  </section>

  <section>
    <h2>Testimonials</h2>
    <p>"My skin improved in 2 weeks!"</p>
    <p>"Affordable and effective products."</p>
  </section>

  <footer>
    <p>Contact us: 0712345678 | Nairobi, Kenya</p>
  </footer>

</body>
</html>
