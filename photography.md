---
layout: default
title: Photography

collections_photo:
  - title: Japan moments
    folder: japan
    description: ""
---

<div id="photography">

  <!-- COLLECTION INDEX -->

  <div id="collection-index">

    <h1>Photography</h1>

    <div class="collection-grid">

      {% assign photos = site.static_files | sort: 'path' %}

      {% for collection in page.collections_photo %}

        {% assign directory = '/assets/photography/' | append: collection.folder | append: '/' %}

        {% for photo in photos %}

          {% assign extension = photo.extname | downcase %}

          {% if photo.path contains directory %}
            {% if extension == '.jpg' or extension == '.jpeg' or extension == '.png' or extension == '.webp' %}

            <a class="collection-card"
               href="#{{ collection.folder }}">

              <div class="collection-cover">
                <img src="{{ photo.path | relative_url }}"
                     alt="{{ collection.title | escape }}"
                     loading="lazy">
              </div>

              <div class="collection-title">
                {{ collection.title }}
              </div>

            </a>

            {% break %}
            {% endif %}
          {% endif %}

        {% endfor %}

      {% endfor %}

    </div>

  </div>


  <!-- OPEN COLLECTION -->

  <div id="collection-view" hidden>

    <aside class="collection-sidebar">

      <a href="#collections" class="back-link">
        ← Photography
      </a>

      {% for collection in page.collections_photo %}

        <a href="#{{ collection.folder }}"
           class="sidebar-link">
          {{ collection.title }}
        </a>

      {% endfor %}

    </aside>


    <div class="collection-content">

      {% for collection in page.collections_photo %}

        <section class="photo-series"
                 data-folder="{{ collection.folder }}"
                 hidden>

          <h1>{{ collection.title }}</h1>

          {% if collection.description != "" %}
            <p class="series-description">
              {{ collection.description }}
            </p>
          {% endif %}

          <div class="large-photographs">

            {% assign directory = '/assets/photography/' | append: collection.folder | append: '/' %}

            {% for photo in photos %}

              {% assign extension = photo.extname | downcase %}

              {% if photo.path contains directory %}
                {% if extension == '.jpg' or extension == '.jpeg' or extension == '.png' or extension == '.webp' %}

                <img data-src="{{ photo.path | relative_url }}"
                     alt="{{ collection.title | escape }} — {{ photo.basename | escape }}"
                     loading="lazy"
                     decoding="async">

                {% endif %}
              {% endif %}

            {% endfor %}

          </div>

          <div class="series-footer">
            <a href="#collections">← All collections</a>
            <button type="button" class="back-top">
              Back to top ↑
            </button>
          </div>

        </section>

      {% endfor %}

    </div>

  </div>

</div>


<style>

/* GENERAL */

#photography [hidden] {
  display: none !important;
}

#photography {
  width: 100%;
}

#photography a {
  text-decoration: none;
  color: inherit;
}


/* COLLECTION INDEX */

.collection-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: 22px;
  row-gap: 40px;
  margin-top: 30px;
  margin-bottom: 60px;
}

.collection-card {
  display: block;
}

.collection-cover {
  overflow: hidden;
  aspect-ratio: 3 / 2;
  background: #f5f5f5;
}

.collection-cover img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s cubic-bezier(.2,.7,.3,1);
}

.collection-title {
  margin-top: 12px;
  font-size: 19px;
  font-weight: 400;
  letter-spacing: 0.4px;
  transition: opacity 0.3s ease;
}


/* MOUSE INTERACTION */

@media (hover: hover) and (pointer: fine) {

  .collection-card:hover img {
    transform: scale(1.07)
               translate(var(--x, 0px), var(--y, 0px));
  }

  .collection-card:hover .collection-title {
    opacity: 0.55;
  }

}


/* OPEN COLLECTION */

#collection-view {
  display: grid;
  grid-template-columns: 175px minmax(0, 1fr);
  gap: 45px;

  width: min(94vw, 1500px);

  position: relative;
  left: 50%;
  transform: translateX(-50%);

  align-items: start;
  margin-top: 25px;
  margin-bottom: 60px;
}


/* SIDEBAR */

.collection-sidebar {
  position: sticky;
  top: 45px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  font-size: 16px;
  line-height: 1.4;
}

.collection-sidebar a {
  transition: opacity 0.25s ease;
}

.collection-sidebar a:hover {
  opacity: 0.5;
}

.back-link {
  margin-bottom: 22px;
  font-weight: 500;
}

.sidebar-link {
  opacity: 0.55;
}

.sidebar-link.active {
  opacity: 1;
  font-weight: 600;
}


/* COLLECTION TITLE */

.collection-content {
  min-width: 0;
}

.photo-series h1 {
  font-size: 30px;
  font-weight: 400;
  margin: 0 0 25px;
}

.series-description {
  max-width: 680px;
  font-size: 17px;
  line-height: 1.6;
  margin-bottom: 35px;
}


/* LARGE PHOTOGRAPHS */

.large-photographs {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.large-photographs img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 0;
  box-shadow: none;
}


/* BOTTOM NAVIGATION */

.series-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 35px;
  font-size: 15px;
}

.series-footer a:hover,
.back-top:hover {
  opacity: 0.5;
}

.back-top {
  background: none;
  border: none;
  padding: 0;
  color: inherit;
  font: inherit;
  cursor: pointer;
}


/* FADE-IN WHEN OPENING A COLLECTION */

.photo-series {
  animation: collection-fade 0.65s ease;
}

@keyframes collection-fade {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}


/* MOBILE */

@media screen and (max-width: 800px) {

  .collection-grid {
    grid-template-columns: 1fr;
    row-gap: 32px;
  }

  .collection-title {
    font-size: 18px;
  }

  #collection-view {
    display: block;
    width: 96vw;
    margin-top: 5px;
  }

  .collection-sidebar {
    position: static;
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 8px 18px;
    margin: 0 8px 30px;
    font-size: 14px;
  }

  .back-link {
    width: 100%;
    margin-bottom: 10px;
  }

  .photo-series h1 {
    font-size: 25px;
    margin: 0 8px 20px;
  }

  .series-description {
    margin: 0 8px 25px;
  }

  .large-photographs {
    gap: 6px;
  }

  .series-footer {
    margin: 25px 8px;
  }

}


/* ACCESSIBILITY */

@media (prefers-reduced-motion: reduce) {

  .collection-cover img,
  .collection-title,
  .photo-series {
    animation: none;
    transition: none;
    transform: none !important;
  }

}

</style>


<script>
(() => {

  const index = document.getElementById("collection-index");
  const view = document.getElementById("collection-view");

  const series = document.querySelectorAll(".photo-series");
  const links = document.querySelectorAll(".sidebar-link");

  const originalTitle = document.title;

  function openCollection() {

    const folder = window.location.hash.slice(1);

    const selected = Array.from(series).find(
      item => item.dataset.folder === folder
    );

    if (!selected) {

      index.hidden = false;
      view.hidden = true;

      document.title = originalTitle;

    } else {

      index.hidden = true;
      view.hidden = false;

      series.forEach(item => {
        item.hidden = item !== selected;
      });

      links.forEach(link => {

        link.classList.toggle(
          "active",
          link.getAttribute("href") === "#" + folder
        );

      });

      // Load images only when opening their collection

      selected.querySelectorAll("img[data-src]").forEach(img => {

        img.src = img.dataset.src;
        img.removeAttribute("data-src");

      });

      document.title =
        selected.querySelector("h1").textContent +
        " | Michele Tortora";

    }

    window.scrollTo(0, 0);

  }

  window.addEventListener("hashchange", openCollection);

  openCollection();


  // Subtle movement of collection covers

  document.querySelectorAll(".collection-cover").forEach(cover => {

    cover.addEventListener("mousemove", event => {

      const rect = cover.getBoundingClientRect();

      const x = (event.clientX - rect.left) / rect.width - 0.5;
      const y = (event.clientY - rect.top) / rect.height - 0.5;

      cover.style.setProperty("--x", `${-x * 12}px`);
      cover.style.setProperty("--y", `${-y * 12}px`);

    });

    cover.addEventListener("mouseleave", () => {

      cover.style.setProperty("--x", "0px");
      cover.style.setProperty("--y", "0px");

    });

  });


  // Back to top

  document.querySelectorAll(".back-top").forEach(button => {

    button.addEventListener("click", () => {

      window.scrollTo({
        top: 0,
        behavior: window.matchMedia(
          "(prefers-reduced-motion: reduce)"
        ).matches ? "auto" : "smooth"
      });

    });

  });

})();
</script>
