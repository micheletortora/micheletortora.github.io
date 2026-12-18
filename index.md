---
layout: default
title: About Me
---

# About Me

<div class="about-container">

  <div class="about-text" markdown="1">

Hi! I'm **Michele Tortora**, a PhD student in Theoretical Particle Physics at [SISSA](https://old.sissa.it/tpp/members.php%3FID=9108.html) in Trieste, under the supervision of [Francesco Benini](https://inspirehep.net/authors/1039881). Originally from Rome, I obtained both my bachelor's and master's degrees in Physics from [Sapienza University of Rome](https://www.phys.uniroma1.it/en).

My research focuses on formal aspects of **quantum field theory** and **quantum gravity**. I am particularly drawn to questions where mathematical precision and physical intuition go hand in hand.

My interests include quantum information and holography, generalized symmetries and their underlying mathematical structures, and non-topological extended objects in quantum theories.

Outside physics, I also enjoy [music]({{ '/music.html' | relative_url }}) and [photography]({{ '/photography.html' | relative_url }}).

  </div>

  <div class="about-photo">
    <img src="{{ '/assets/images/photosissa.jpeg' | relative_url }}"
         alt="Michele Tortora">
  </div>

</div>

<div class="contact-section">

  Feel free to get in touch at
  <span id="email">mitorto (at) sissa (dot) it</span>.

</div>

<style>

.about-container {
  display: flex;
  align-items: flex-start;
  gap: 35px;
}

.about-text {
  flex: 1;
  min-width: 0;
}

.about-text p {
  text-align: justify;
  line-height: 1.7;
  -webkit-hyphens: auto;
  hyphens: auto;
}

.about-photo {
  flex: 0 0 200px;
}

.about-photo img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 6px;
  transition: transform 0.5s ease;
}

.about-photo img:hover {
  transform: scale(1.025);
}

.contact-section {
  margin-top: 20px;
  padding-top: 25px;
  padding-bottom: 20px;
  border-top: 1px solid #dedede;
  text-align: center;
}

.academic-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 8px 15px;
  margin-top: 15px;
  font-size: 16px;
}

.academic-links span {
  color: #999;
}

.academic-links a {
  text-decoration: none;
  transition: opacity 0.25s ease;
}

.academic-links a:hover {
  opacity: 0.6;
}

@media screen and (max-width: 768px) {

  .about-container {
    flex-direction: column;
    align-items: center;
    gap: 25px;
  }

  .about-photo {
    order: -1;
    flex: none;
    width: 40%;
    max-width: 160px;
  }

  .about-text {
    width: 100%;
  }

  .about-text p {
    font-size: 17px;
    line-height: 1.65;
  }

  .academic-links {
    gap: 8px 12px;
    font-size: 15px;
  }

}

</style>

<script>
  const username = "mitorto";
  const domain = "sissa";
  const extension = "it";

  const email = username + "@" + domain + "." + extension;

  const link = document.createElement("a");
  link.href = "mailto:" + email;
  link.textContent = email;

  document.getElementById("email").replaceChildren(link);
</script>
