<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>موسسه فرهنگی آموزشی بقیه الله عج</title>
  <style>

   /* نوار عنوان باریک، کشیده و شیشه‌ای */
.title-banner {
  margin-top: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 90%;
  max-width: 1000px;
  min-height: 80px;
  backdrop-filter: blur(10px);
  background-color: rgba(0, 0, 0, 0.25);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  padding: 1rem 2rem;
  text-align: center;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
  margin-bottom: 2rem;
}

/* تنظیم فونت برای خط "عج" کمی بالاتر (اختیاری) */
.title-banner h1 span:last-child {
  position: relative;
  top: -0.3em;
  font-size: 0.7em;
  opacity: 0.9;
}
    /* تنظیمات کلی */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Tahoma', sans-serif;
      direction: rtl;
      color: #fff;
      height: 100vh;
      display: flex;
      flex-direction: column;
      transition: background 1s ease; /* انیمیشن پس‌زمینه */
    }

    /* --- صفحه اصلی: تصویر ثابت --- */
    body.home {
      background-image: url('https://th.bing.com/th/id/R.ec61c2b31b678847948891863ab96ac0?rik=zptajGQoO1gqkQ&riu=http%3a%2f%2fs9.picofile.com%2ffile%2f8356743726%2felias313_36.jpg&ehk=MHVaVekrfOo%2bIFiXbPjvt53z7TTlyZWl35enO5U1m7Y%3d&risl=&pid=ImgRaw&r=0');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
    }

    /* --- بقیه بخش‌ها: پس‌زمینه متحرک رنگی --- */
    body:not(.home) {
      background: linear-gradient(-45deg, #0c1445, #1e2a5a, #0b1a3a, #1c2447);
      background-size: 400% 400%;
      animation: gradientBG 15s ease infinite;
    }

    @keyframes gradientBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* نوار بالایی شیشه‌ای مات */
    header {
      backdrop-filter: blur(10px);
      background-color: rgba(255, 255, 255, 0.1);
      border-bottom: 1px solid rgba(255, 255, 255, 0.2);
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      z-index: 100;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 2rem;
    }

    nav a {
      color: white;
      text-decoration: none;
      font-size: 1.1rem;
      cursor: pointer;
      transition: color 0.3s ease;
    }

    nav a:hover {
      color: #a3d9ff;
    }

    /* دکمه ورود/ثبت نام */
    .auth-btn {
      background-color: rgba(255, 255, 255, 0.2);
      border: 1px solid rgba(255, 255, 255, 0.3);
      padding: 0.5rem 1rem;
      border-radius: 6px;
      color: white;
      font-size: 0.9rem;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .auth-btn:hover {
      background-color: rgba(255, 255, 255, 0.3);
      color: #e0f7fa;
    }

    /* محتوای اصلی */
    main {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 2rem;
      text-align: center;
    }

    /* عنوان اصلی وسط صفحه */
.main-title {
  text-align: center;
  backdrop-filter: blur(12px);
  background-color: rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 3rem 4rem;
  border-radius: 16px;
  max-width: 900px;
  width: 90%;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
  z-index: 10;
}

.main-title h1 {
  font-size: 2.7rem;
  color: #ffffff;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
  margin-bottom: 1.2rem;
  line-height: 1.4;
}

.main-title p {
  font-size: 1.3rem;
  color: #e0e7ff;
  opacity: 0.9;
}

    /* مخفی کردن محتوای غیرصفحه اصلی */
    .page {
      display: none;
    }

    .page.active {
      display: flex;
      flex-direction: column;
      width: 100%;
    }
  </style>
</head>
<body class="home"> <!-- صفحه اصلی فعال است -->

  <!-- نوار بالایی -->
  <header>
    <nav>
      <ul>
        <li><a onclick="showPage('home')">صفحه اصلی</a></li>
        <li><a onclick="showPage('about')">معرفی موسسه</a></li>
        <li><a onclick="showPage('courses')">دوره‌ها</a></li>
        <li><a onclick="showPage('blog')">وبلاگ</a></li>
        <li><a onclick="showPage('contact')">ارتباط با ما</a></li>
      </ul>
    </nav>
    <button class="auth-btn">ورود / ثبت‌نام</button>
  </header>

  <!-- محتوای اصلی -->
  <main>
 
    <!-- نوار عنوان سایت -->
    <div class="title-banner">
      <h1>موسسه فرهنگی آموزشی بقیه الله عج</h1>
    </div>

<!-- نمونه صفحه‌های بعدی (هنوز خالی، بعداً پر می‌کنیم) -->
    <div id="about" class="page">
      <h2>معرفی موسسه</h2>
      <p>اینجا متن معرفی موسسه قرار می‌گیرد...</p>
    </div>

    <div id="courses" class="page">
      <h2>دوره‌های آموزشی</h2>
      <p>لیست دوره‌های ما به زودی اضافه می‌شود...</p>
    </div>

    <div id="blog" class="page">
      <h2>وبلاگ</h2>
      <p>مقالات و مطالب آموزشی در اینجا منتشر می‌شود...</p>
    </div>

    <div id="contact" class="page">
      <h2>ارتباط با ما</h2>
      <p>فرم تماس و اطلاعات تماس اینجا قرار می‌گیرد...</p>
    </div>
  </main>

  <script>
    // تابع نمایش صفحه و تغییر پس‌زمینه
    function showPage(pageId) {
      // مخفی کردن همه صفحات
      document.querySelectorAll('.page').forEach(p => {
        p.classList.remove('active');
      });

      // نمایش صفحه مورد نظر
      document.getElementById(pageId).classList.add('active');

      // تغییر کلاس بدی برای مدیریت پس‌زمینه
      if (pageId === 'home') {
        document.body.className = 'home';
      } else {
        document.body.className = ''; // فعال کردن انیمیشن رنگی
      }
    }
  </script>

</body>
</html>
