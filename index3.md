---
layout: default
title: About Me
---

# About Me

<div class="about-container"> 
  <div class="about-text" markdown="1">
    
  Hi! I'm **Michele Tortora**, a PhD student in Theoretical Particle Physics at [SISSA](https://old.sissa.it/tpp/members.php%3FID=9108.html), supervised by Francesco Benini. I'm originally from Rome, where I obtained my bachelor's and master's degrees in Physics from [Sapienza University of Rome](https://www.phys.uniroma1.it/en).

  My current research focuses on formal aspects of **quantum field theory** and **quantum gravity**, which I approach combining mathematical precision with physical understanding of the questions at hand. My research interests include quantum information and holography, generalized
symmetries and their mathematical structures, non-topological extended objects in quantum
theories, and more.


  You can contact me by email at <span id="email">mitorto (at) sissa (dot) it</span>, and check out my research papers on [INSPIRE HEP](https://inspirehep.net/authors/2918989).

  </div> 
  <div class="about-photo"> 
    <img src="{{ '/assets/images/photosissa.jpeg' | relative_url }}" alt="Me"> 
  </div> 
</div>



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

<br>

