# InterStellar
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>InterStellar</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      color: #ffffff;
      text-align: center;
      background-color: #050510;
      /* Full-Screen Moving GIF Background */
      background-image: url('8db00c01-2980-45b0-bfb7-8ac9d44c0b4f.gif');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      background-repeat: no-repeat;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Dark tint so your white title stands out clearly */
    .overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      background: rgba(5, 5, 16, 0.45);
      z-index: -1;
    }

    header {
      padding: 60px 20px 20px;
    }

    h1 {
      font-size: 3rem;
      letter-spacing: 4px;
      text-transform: uppercase;
      text-shadow: 0 0 15px #ffffff, 0 0 30px #00d2ff;
    }

    p.subtitle {
      color: #d0d8e8;
      margin-top: 10px;
      font-size: 1.1rem;
      letter-spacing: 1px;
    }
  </style>
</head>
<body>

  <div class="overlay"></div>

  <!-- Site Title -->
  <header>
    <h1>InterStellar</h1>
    <p class="subtitle">Explore. Launch. Play.</p>
  </header>

</body>
</html>
