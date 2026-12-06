
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Al Monirul Islam | Official Website</title>
  <meta name="description" content="Welcome to the personal website of Al Monirul Islam.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: #080d1a;
      color: white;
      overflow-x: hidden;
    }

    .background-glow {
      position: fixed;
      width: 350px;
      height: 350px;
      background: #6d28d9;
      filter: blur(150px);
      opacity: .25;
      top: 20%;
      left: -100px;
      z-index: -1;
    }

    header {
      width: 100%;
      padding: 25px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: absolute;
      top: 0;
      z-index: 10;
    }

    .logo {
      font-size: 28px;
      font-weight: 800;
      color: #a78bfa;
    }

    nav a {
      color: #ddd;
      text-decoration: none;
      margin-left: 25px;
      font-size: 14px;
      transition: .3s;
    }

    nav a:hover {
      color: #a78bfa;
    }

    .hero {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 110px 20px 60px;
    }

    .hero-content {
      max-width: 750px;
      animation: fadeUp 1.2s ease;
    }

    .profile {
      width: 155px;
      height: 155px;
      border-radius: 50%;
      border: 3px solid #8b5cf6;
      padding: 5px;
      margin-bottom: 25px;
      box-shadow: 0 0 35px #7c3aed88;
      object-fit: cover;
    }

    .welcome {
      color: #a78bfa;
      font-size: 13px;
      letter-spacing: 4px;
      margin-bottom: 15px;
    }

    h1 {
      font-size: clamp(35px, 7vw, 65px);
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 15px;
    }

    h1 span {
      background: linear-gradient(90deg, #818cf8, #c084fc);
      -webkit-background-clip: text;
      color: transparent;
    }

    .subtitle {
      font-size: clamp(17px, 3vw, 24px);
      color: #c4b5fd;
      margin-bottom: 20px;
    }

    .description {
      color: #9ca3af;
      font-size: 15px;
      line-height: 1.9;
      margin: 0 auto 30px;
      max-width: 550px;
    }

    .btn {
      display: inline-block;
      text-decoration: none;
      padding: 14px 28px;
      border-radius: 30px;
      background: linear-gradient(90deg, #6d28d9, #8b5cf6);
      color: white;
      font-size: 14px;
      font-weight: 600;
      transition: .3s;
      box-shadow: 0 5px 25px #7c3aed55;
    }

    .btn:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 35px #8b5cf6aa;
    }

    section {
      padding: 90px 10%;
      text-align: center;
    }

    .section-title {
      font-size: 32px;
      margin-bottom: 20px;
    }

    .section-title span {
      color: #a78bfa;
    }

    .about-card {
      max-width: 650px;
      margin: 25px auto;
      padding: 35px;
      background: #111a2e;
      border: 1px solid #283451;
      border-radius: 20px;
      line-height: 2;
      color: #cbd5e1;
    }

    .socials {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 15px;
      margin-top: 30px;
    }

    .socials a {
      text-decoration: none;
      color: white;
      border: 1px solid #59408e;
      padding: 12px 24px;
      border-radius: 30px;
      transition: .3s;
    }

    .socials a:hover {
      background: #7c3aed;
      transform: translateY(-4px);
    }

    footer {
      border-top: 1px solid #263149;
      text-align: center;
      padding: 30px 15px;
      color: #64748b;
      font-size: 13px;
    }

    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(40px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @media(max-width: 650px) {
      header {
        padding: 20px 5%;
      }

      nav a {
        margin-left: 10px;
        font-size: 11px;
      }

      .logo {
        font-size: 23px;
      }

      section {
        padding: 70px 6%;
      }

      .profile {
        width: 130px;
        height: 130px;
      }
    }
  </style>
</head>

<body>

  <div class="background-glow"></div>

  <header>
    <div class="logo">AM.</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">

        <!-- Replace profile.jpg with your own photo -->
        <img
          src="profile.jpg"
          alt="Al Monirul Islam"
          class="profile"
          onerror="this.style.display='none'"
        >

        <p class="welcome">WELCOME TO MY WORLD</p>

        <h1>AL <span>MONIRUL ISLAM</span></h1>

        <p class="subtitle">
          Dream Big. Stay Focused.
        </p>

        <p class="description">
          Creating my own path, chasing dreams
          and making every moment count.
          Welcome to my personal website!
        </p>

        <a
          href="https://www.instagram.com/monirul_furious/"
          target="_blank"
          rel="noopener noreferrer"
          class="btn"
        >
          Visit My Instagram ↗
        </a>

      </div>
    </section>

    <section id="about">
      <h2 class="section-title">
        About <span>Me</span>
      </h2>

      <div class="about-card">
        Hello! I'm <strong>Al Monirul Islam</strong>.

        <br><br>

        Welcome to my personal website.
        This is my little corner of the internet
        where you can learn more about me and
        connect with me on social media.

        <br><br>

        Dream big, work hard and never give up!
      </div>
    </section>

    <section id="contact">
      <h2 class="section-title">
        Connect <span>With Me</span>
      </h2>

      <p style="color:#9ca3af">
        Let's connect and stay in touch.
      </p>

      <div class="socials">
        <a
          href="https://www.instagram.com/monirul_furious/"
          target="_blank"
          rel="noopener noreferrer"
        >
          Instagram ↗
        </a>
      </div>
    </section>
  </main>

  <footer>
    © 2026 Al Monirul Islam. All Rights Reserved.
    <br><br>
    Made with ❤️
  </footer>

</body>
</html>

