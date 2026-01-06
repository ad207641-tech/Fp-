# Fp-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Flexbox Puzzle Assignment</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>

  <main class="grid-container">

    <!-- Section 1: Header -->
    <header class="header">
      <h1>Your Name</h1>
      <h2>Fish Puzzle</h2>
      <p>Completed on: <strong>January 6, 2026</strong></p>
    </header>

    <!-- Section 2: Puzzle -->
    <section class="puzzle-section">
      <h3>Flexbox Puzzle</h3>

      <div class="puzzle-container">
        <img src="images/fish1.jpg" alt="Fish piece 1">
        <img src="images/fish2.jpg" alt="Fish piece 2">
        <img src="images/fish3.jpg" alt="Fish piece 3">
        <img src="images/fish4.jpg" alt="Fish piece 4">
        <img src="images/fish5.jpg" alt="Fish piece 5">
        <img src="images/fish6.jpg" alt="Fish piece 6">
        <img src="images/fish7.jpg" alt="Fish piece 7">
        <img src="images/fish8.jpg" alt="Fish piece 8">
        <img src="images/fish9.jpg" alt="Fish piece 9">

        <!-- Faulty puzzle piece (hidden) -->
        <img src="images/fish-wrong.jpg" class="hidden" alt="Wrong piece">
      </div>
    </section>

    <!-- Section 3: Explanation -->
    <section class="info-section">
      <h3>How This Works</h3>
      <ul>
        <li>CSS Grid is used for page layout</li>
        <li>Flexbox is used to assemble the puzzle</li>
        <li>The incorrect puzzle piece is hidden using <code>display: none</code></li>
        <li>Images are stored in a dedicated image folder</li>
      </ul>
    </section>

  </main>

</body>
</html>