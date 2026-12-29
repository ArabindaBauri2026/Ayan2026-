
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Arabinda | Portfolio</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #10142f, #25205a, #102e46);
      color: white;
      min-height: 100vh;
    }
    header {
      padding: 22px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    .logo { color: #67e8f9; font-size: 25px; font-weight: bold; }
    nav a {
      color: white;
      text-decoration: none;
      margin-left: 16px;
    }
    main {
      min-height: 75vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 40px 20px;
    }
    .tag {
      color: #67e8f9;
      letter-spacing: 3px;
    }
    h1 { font-size: clamp(38px, 8vw, 68px); margin: 16px 0; }
    h1 span { color: #67e8f9; }
    p { color: #d8dff5; font-size: 18px; line-height: 1.8; }
    .btn {
      display: inline-block;
      margin-top: 20px;
      padding: 14px 24px;
      background: #67e8f9;
      color: #10142f;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
    }
    section { text-align: center; padding: 35px 20px; }
    footer { text-align: center; padding: 25px; color: #c4cbe0; }
  </style>
</head>
<body>
  <header>
    <div class="logo">ARABINDA.</div>
    <nav><a href="#home">Home</a><a href="#about">About</a></nav>
  </header>
  <main id="home">
    <div class="tag">WELCOME TO MY PORTFOLIO</div>
    <h1>Hello, I'm <span>Arabinda</span></h1>
    <p>Beginner Web Developer<br>Learning • Creating • Growing</p>
    <a class="btn" href="#about">Explore My Website</a>
  </main>
  <section id="about">
    <h2>About Me</h2>
    <p>I'm Arabinda. I'm learning website development<br>and building my skills step by step.</p>
  </section>
  <footer>© 2026 Arabinda | My Personal Portfolio</footer>
</body>
</html>
