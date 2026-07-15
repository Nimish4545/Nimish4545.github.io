---
layout: page
title: Contact Me
subtitle: I'd love to hear from you
permalink: /contact/
---

<!--
  Note: GitHub Pages is static hosting — this form needs a form backend
  to actually deliver emails (GitHub Pages cannot run server code).
  Two simple, free-tier-friendly options:
    1. Formspree (https://formspree.io) — replace YOUR_FORM_ID below.
    2. A plain "mailto:" link — no setup needed, but opens the visitor's
       email client instead of submitting inline.
  Pick one and let me know if you'd like help wiring it up.
-->

<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  <div>
    <label for="name">Name</label>
    <input type="text" id="name" name="name" required>
  </div>
  <div>
    <label for="email">Email</label>
    <input type="email" id="email" name="email" required>
  </div>
  <div>
    <label for="message">Message</label>
    <textarea id="message" name="message" rows="5" required></textarea>
  </div>
  <button class="btn-primary" type="submit" style="border:none;cursor:pointer;">Send Message</button>
</form>

<div class="social-links">
  <a href="mailto:nimish2007bansal@gmail.com" class="social-icon" aria-label="Gmail">
    <i class="fa-solid fa-envelope"></i>
  </a>
  <a href="https://github.com/Nimish4545" class="social-icon" aria-label="GitHub" target="_blank" rel="noopener">
    <i class="fa-brands fa-github"></i>
  </a>
  <a href="https://linkedin.com/in/nimish-bansal45" class="social-icon" aria-label="LinkedIn" target="_blank" rel="noopener">
    <i class="fa-brands fa-linkedin"></i>
  </a>
  <a href="https://instagram.com/nimish_45" class="social-icon" aria-label="Instagram" target="_blank" rel="noopener">
    <i class="fa-brands fa-instagram"></i>
  </a>
  <a href="https://substack.com/@nimish45?utm_source=share&utm_medium=android&r=481at4" class="social-icon" aria-label="Substack" target="_blank" rel="noopener">
    <i class="fa-brands fa-substack"></i>
  </a>
</div>
