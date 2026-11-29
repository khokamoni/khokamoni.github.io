---
permalink: /
title: Academic Pages is a ready-to-fork GitHub Pages template for academic personal websites
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jane Doe — Bio</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f4f6f8;
      color: #2d3748;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 24px;
      line-height: 1.6;
    }

    .card {
      background: #ffffff;
      max-width: 560px;
      width: 100%;
      padding: 40px;
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
      text-align: center;
    }

    .avatar {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      object-fit: cover;
      margin: 0 auto 20px;
      display: block;
      border: 4px solid #e2e8f0;
    }

    h1 {
      font-size: 1.75rem;
      margin-bottom: 4px;
    }

    .role {
      color: #4299e1;
      font-weight: 600;
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      margin-bottom: 20px;
    }

    .bio {
      color: #4a5568;
      margin-bottom: 24px;
    }

    .links {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .links a {
      text-decoration: none;
      color: #ffffff;
      background: #4299e1;
      padding: 10px 20px;
      border-radius: 8px;
      font-size: 0.9rem;
      font-weight: 500;
      transition: background 0.2s ease;
    }

    .links a:hover {
      background: #2b6cb0;
    }
  </style>
</head>
<body>
  <main class="card">
    <img
      class="avatar"
      src="https://via.placeholder.com/120"
      alt="Profile photo of Jane Doe"
    />
    <h1>Jane Doe</h1>
    <p class="role">Web Developer</p>

    <p class="bio">
      Hi! I'm Jane, a front-end developer based in Portland. I love building
      clean, accessible interfaces and turning ideas into working products.
      When I'm not coding, you'll find me hiking or reading sci-fi novels.
    </p>

    <div class="links">
      <a href="mailto:jane@example.com">Email</a>
      <a href="https://github.com/" target="_blank" rel="noopener">GitHub</a>
      <a href="https://linkedin.com/" target="_blank" rel="noopener">LinkedIn</a>
    </div>
  </main>
</body>
</html>