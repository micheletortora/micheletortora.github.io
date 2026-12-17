---
layout: default
title: Music
---

# Music

I play piano and keyboards in the band **Disco Zodiac**. We released our debut album, *RetroPop*, in 2021 and the single *Libellula* in 2024.

You can listen to our music on the following platforms:

<div class="music-links">

  <a href="https://open.spotify.com/search/Disco%20Zodiac"
     target="_blank" rel="noopener">
    <img src="https://cdn.simpleicons.org/spotify/1DB954" alt="">
    Spotify
  </a>

  <a href="https://music.apple.com/it/artist/disco-zodiac/933820338"
     target="_blank" rel="noopener">
    <img src="https://cdn.simpleicons.org/applemusic/FA243C" alt="">
    Apple Music
  </a>

  <a href="https://music.amazon.com/artists/B00OXT1V6Q/disco-zodiac"
     target="_blank" rel="noopener">
    <img src="https://www.google.com/s2/favicons?domain=music.amazon.com&sz=64" alt="">
    Amazon Music
  </a>

  <a href="https://www.deezer.com/search/Disco%20Zodiac"
     target="_blank" rel="noopener">
    <img src="https://cdn.simpleicons.org/deezer/A238FF" alt="">
    Deezer
  </a>

  <a href="https://music.youtube.com/search?q=Disco+Zodiac"
     target="_blank" rel="noopener">
    <img src="https://cdn.simpleicons.org/youtubemusic/FF0000" alt="">
    YouTube Music
  </a>

</div>

<style>
.music-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  margin: 30px 0;
}

.music-links a {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  font-size: 15px;
  text-decoration: none;
  transition: transform 0.2s ease;
}

.music-links a:hover {
  transform: translateY(-4px);
}

.music-links img {
  width: 36px;
  height: 36px;
  object-fit: contain;
}

@media screen and (max-width: 600px) {
  .music-links {
    gap: 18px;
  }

  .music-links img {
    width: 30px;
    height: 30px;
  }

  .music-links a {
    font-size: 13px;
  }
}
</style>

<!-- Optional band photograph -->

{% if site.static_files | where: "path", "/assets/images/discozodiac.jpg" | first %}
<img src="{{ '/assets/images/discozodiac.jpg' | relative_url }}"
     alt="Disco Zodiac"
     style="display: block; width: 100%; max-width: 600px;
            margin: 30px auto; border-radius: 8px;">
{% endif %}
