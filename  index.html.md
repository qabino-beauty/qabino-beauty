<!DOCTYPE html>  
<html lang="fa">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>فروشگاه لوازم آرایشی و عطر</title>  
  <style>  
    body {  
      font-family: tahoma, sans-serif;  
      margin: 0;  
      padding: 0;  
      background: #fff;  
      color: #333;  
    }  
    header {  
      background: #ff6f91;  
      color: white;  
      padding: 1rem 2rem;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
    }  
    header h1 { margin: 0; font-size: 1.5rem; }  
    nav a {  
      color: white;  
      margin: 0 10px;  
      text-decoration: none;  
      font-weight: bold;  
    }  
    .hero {  
      background: url('https://images.unsplash.com/photo-1613470207920-8b9b66c0f3f1?auto=format&fit=crop&w=1350&q=80') center/cover no-repeat;  
      height: 300px;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      color: white;  
      font-size: 2rem;  
      font-weight: bold;  
    }  
    .products {  
      padding: 2rem;  
      display: grid;  
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));  
      gap: 1.5rem;  
    }  
    .product {  
      border: 1px solid #ddd;  
      border-radius: 8px;  
      padding: 1rem;  
      text-align: center;  
      transition: 0.3s;  
    }  
    .product:hover { box-shadow: 0 4px 10px rgba(0,0,0,0.1); }  
    .product img {  
      max-width: 100%;  
      border-radius: 6px;  
    }  
    .btn {  
      display: inline-block;  
      margin-top: 10px;  
      padding: 8px 16px;  
      background: #ff6f91;  
      color: white;  
      border-radius: 4px;  
      text-decoration: none;  
      transition: 0.3s;  
    }  
    .btn:hover { background: #ff3c6f; }  
    footer {  
      text-align: center;  
      padding: 1rem;  
      background: #f8f8f8;  
      margin-top: 2rem;  
      font-size: 0.9rem;  
    }  
  </style>  
</head>  
<body>  
  <header>  
    <h1>Qabino Beauty</h1>  
    <nav>  
      <a href="#">خانه</a>  
      <a href="#">محصولات</a>  
      <a href="#">تماس با ما</a>  
    </nav>  
  </header>  
  
  <section class="hero">  
    ✨ زیبایی واقعی از اینجا شروع می‌شود ✨  
  </section>  
  
  <section class="products">  
    <div class="product">  
      <img src="https://images.unsplash.com/photo-1601049676869-702ea24cfd08?auto=format&fit=crop&w=600&q=80" alt="رژ لب">  
      <h3>رژ لب مات</h3>  
      <p>قیمت: 250,000 تومان</p>  
      <a href="#" class="btn">افزودن به سبد</a>  
    </div>  
    <div class="product">  
      <img src="https://images.unsplash.com/photo-1585386959984-a41552231602?auto=format&fit=crop&w=600&q=80" alt="عطر زنانه">  
      <h3>عطر زنانه</h3>  
      <p>قیمت: 1,200,000 تومان</p>  
      <a href="#" class="btn">افزودن به سبد</a>  
    </div>  
    <div class="product">  
      <img src="https://images.unsplash.com/photo-1612817159949-df4f2ff45d4c?auto=format&fit=crop&w=600&q=80" alt="کرم پودر">  
      <h3>کرم پودر</h3>  
      <p>قیمت: 480,000 تومان</p>  
      <a href="#" class="btn">افزودن به سبد</a>  
    </div>  
    <div class="product">  
      <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?auto=format&fit=crop&w=600&q=80" alt="عطر مردانه">  
      <h3>عطر مردانه</h3>  
      <p>قیمت: 980,000 تومان</p>  
      <a href="#" class="btn">افزودن به سبد</a>  
    </div>  
  </section>  
  
  <footer>  
    © 2025 Qabino Beauty – تمامی حقوق محفوظ است.  
  </footer>  
</body>  
</html>  
