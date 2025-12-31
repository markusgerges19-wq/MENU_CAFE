<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <title>منيو Espresso Cup</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body { font-family: 'Cairo', Arial, sans-serif; background: #f5e6d3; color: #4b2e05; margin: 0; }
    header, footer { background: #d2b48c; padding: 20px; text-align: center; }
    h1, h2 { margin: 10px 0; }
    .menu-section { margin: 30px auto; max-width: 700px; background: #fff8ee; border-radius: 10px; padding: 20px; box-shadow: 0 2px 8px #eee; }
    ul { list-style: none; padding: 0; }
    li { padding: 8px 0; border-bottom: 1px solid #eee; display: flex; justify-content: space-between; }
    .price { font-weight: bold; }
    @media (max-width: 600px) {
      .menu-section { padding: 10px; }
      li { font-size: 15px; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Espresso Cup</h1>
    <p>منيو الكافيه</p>
  </header>

  <section class="menu-section">
    <h2>المشروبات الساخنة</h2>
    <ul>
      <li><span>شاي</span><span class="price">25</span></li>
      <li><span>شاي نكهات</span><span class="price">30</span></li>
      <li><span>اعشاب</span><span class="price">30</span></li>
      <li><span>نسكافيه</span><span class="price">35</span></li>
      <li><span>لبن ساخن</span><span class="price">40</span></li>
      <li><span>هوت سيدر</span><span class="price">60</span></li>
    </ul>
  </section>

  <!-- كرر نفس الهيكل للأقسام الأخرى مثل القهوة، الفروبي، العصائر، الكيك، إلخ -->

  <footer>
    <p>العنوان: الوسطي - امام الساحة الشعبية - اول شارع النيل - بجوار مستشفى الفجر</p>
    <p>للتواصل: 01144144941 - 01029030205</p>
  </footer>
</body>
</html>
