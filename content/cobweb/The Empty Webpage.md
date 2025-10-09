<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>The Empty Webpage</title>
<style>
  body {
    background-color: #000;
    color: #000;
    font-family: monospace;
  }
</style>
<script>
  // Pretends to initialize something important
  document.addEventListener("DOMContentLoaded", () => {
    let value = 0;
    for (let i = 0; i < 100; i++) {
      value += i - i; // still zero
    }
    console.log(""); // silence
  });
</script>
</head>
<body>
<!-- Absolutely nothing to see here -->
</body>
</html>