Sheetal & Sawan - 2nd anniversary site (10 December 2026)

WHAT'S INSIDE
  index.html   The whole site: HTML, CSS, JavaScript and the WebGL shaders.
  photos/      The four photos used in the plates.

YOUR OWN MUSIC
  Copy your audio file into this folder, next to index.html, named exactly:
      a_thousand_year.mp3
  The site then plays it instead of its built-in tune: it fades in, loops,
  and starts by itself (at once where the browser allows sound, otherwise at
  the visitor's first tap anywhere). The "Play music" button pauses and resumes
  it, and the YouTube buttons hide themselves while your file is there.
  To use a different file name, change SONG near the top of the main script.
  If the file is missing, the built-in tune plays as before.

HOW TO VIEW IT
  Best: put this folder on any static host, for example drag the folder onto
  https://app.netlify.com/drop, or publish it with GitHub Pages or Vercel.

  On your own computer, start a small server inside this folder:
      python -m http.server 8000
  then open http://localhost:8000 in your browser.

  Double-clicking index.html also works (music included), but the photos then
  play as a simple slideshow, because browsers don't let 3D (WebGL) effects
  read image files straight from your disk.

  An internet connection is needed: three.js r128 loads from
  cdnjs.cloudflare.com and the fonts from Google Fonts.

WHERE TO EDIT (all inside index.html)
  Dates        WED and ANN near the top of the main script (India time).
  Captions     The PL array near the end of the script.
  Music file   SONG near the top of the main script.
  Built-in     MEL and BASS arrays: the original fallback tune.
