---
layout: page
permalink: /lifestyle.html
title: Beyond Work
---

<style>
.lifestyle-container {
  max-width: 1000px;
  margin: 0 auto;
}

.lifestyle-intro {
  padding: 25px 0 35px;
  line-height: 1.9;
  font-size: 16px;
}

.lifestyle-section {
  margin-bottom: 55px;
}

.lifestyle-section h2 {
  font-size: 25px;
  font-weight: 600;
  margin-bottom: 18px;
  letter-spacing: -0.5px;
}

.lifestyle-description {
  line-height: 1.85;
  margin-bottom: 24px;
}

.lifestyle-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.lifestyle-card {
  overflow: hidden;
  border-radius: 12px;
  background: rgba(128, 128, 128, 0.05);
}

.lifestyle-card a {
  display: block;
  overflow: hidden;
}

.lifestyle-card img {
  width: 100%;
  height: 380px;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.lifestyle-card:hover img {
  transform: scale(1.035);
}

.lifestyle-caption {
  padding: 16px 20px;
}

.lifestyle-caption-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 5px;
}

.lifestyle-caption-subtitle {
  font-size: 13px;
  opacity: 0.7;
}

.music-showcase {
  border-radius: 12px;
  overflow: hidden;
}

.music-showcase img {
  width: 100%;
  height: auto;
  display: block;
}

.lifestyle-quote {
  text-align: center;
  padding: 35px 20px;
  margin: 40px 0;
  font-family: Georgia, serif;
  font-size: 22px;
  font-style: italic;
  line-height: 1.7;
  border-top: 1px solid rgba(128,128,128,0.2);
  border-bottom: 1px solid rgba(128,128,128,0.2);
}

@media (max-width: 600px) {
  .lifestyle-grid {
    grid-template-columns: 1fr;
  }

  .lifestyle-card img {
    height: auto;
  }

  .lifestyle-quote {
    font-size: 19px;
  }
}
</style>

<div class="lifestyle-container">

<div class="lifestyle-intro" markdown="1">

## A Life Beyond Work

Beyond numbers, analytical thinking, and professional pursuits, I have a deep appreciation for aesthetics, design, and creative expression.

I enjoy exploring the intersection of logic and imagination — finding beauty in everyday details, transforming ideas into tangible creations, and expressing emotions through different artistic mediums.

This website itself reflects that philosophy. Inspired by the colours of my two universities, its dynamic red-and-blue design symbolises personal growth, the courage to transcend boundaries, and the pursuit of new possibilities.

For me, creativity is not simply a hobby. It is a way of observing, interpreting, and experiencing the world.

</div>

<div class="lifestyle-section" markdown="1">

## A Personal Glimpse

<div class="lifestyle-description">
I appreciate understated elegance, thoughtful details, and the beauty of ordinary moments. My personal aesthetic is a reflection of how I see the world — intentional, curious, and quietly expressive.
</div>

<div class="lifestyle-grid">

  <div class="lifestyle-card">
    <a href="{{ site.baseurl }}/images/lifestyle/personal-photo1.jpg" class="image-popup">
      <img src="{{ site.baseurl }}/images/lifestyle/personal-photo1.jpg" alt="Personal photograph" loading="lazy">
    </a>
  </div>

  <div class="lifestyle-card">
    <a href="{{ site.baseurl }}/images/lifestyle/personal-photo2.jpg" class="image-popup">
      <img src="{{ site.baseurl }}/images/lifestyle/personal-photo2.jpg" alt="Personal lifestyle photograph" loading="lazy">
    </a>
  </div>

</div>

</div>

<div class="lifestyle-section" markdown="1">

## The Art of Making

<div class="lifestyle-description">
I have always been drawn to the process of turning imagination into something tangible. Designing and crafting jewelry allows me to explore the interplay of color, texture, proportion, and form. From selecting materials to refining the smallest details, I enjoy creating pieces that carry a sense of individuality and personal meaning.
</div>

<div class="lifestyle-grid">

  <div class="lifestyle-card">
    <a href="{{ site.baseurl }}/images/lifestyle/jewelry-making.jpg" class="image-popup">
      <img src="{{ site.baseurl }}/images/lifestyle/jewelry-making.jpg" alt="Handcrafted jewelry design" loading="lazy">
    </a>
    <div class="lifestyle-caption">
      <div class="lifestyle-caption-title">Jewelry Design</div>
      <div class="lifestyle-caption-subtitle">
        An exploration of materials, textures, and aesthetics.
      </div>
    </div>
  </div>

  <div class="lifestyle-card">
    <a href="{{ site.baseurl }}/images/lifestyle/necklace-making.jpg" class="image-popup">
      <img src="{{ site.baseurl }}/images/lifestyle/necklace-making.jpg" alt="Handcrafted necklace" loading="lazy">
    </a>
    <div class="lifestyle-caption">
      <div class="lifestyle-caption-title">Necklace Making</div>
      <div class="lifestyle-caption-subtitle">
        Where imagination takes a tangible form.
      </div>
    </div>
  </div>

</div>

</div>

<div class="lifestyle-section" markdown="1">

## Music as a Creative Language

<div class="lifestyle-description">
Music production is another space where my analytical and artistic sides meet. I am fascinated by how melodies, rhythms, harmonies, and sonic textures can be arranged to create an emotional experience.

Whether experimenting with sounds, developing musical ideas, or shaping an atmosphere, I find joy in the process of creating something that cannot always be expressed through words.
</div>

<div class="music-showcase">
  <a href="{{ site.baseurl }}/images/lifestyle/music-production.jpg" class="image-popup">
    <img src="{{ site.baseurl }}/images/lifestyle/music-production.jpg" alt="Music production and creative process" loading="lazy">
  </a>
</div>

</div>

<div class="lifestyle-quote">
"Logic shapes how I understand the world.<br>
Aesthetics shapes how I experience it."
</div>

</div>

