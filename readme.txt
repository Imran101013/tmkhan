=== TMKhan Builders & Developers — homepage prototype ===

A static prototype of the TMKhan Builders & Developers homepage. There is no
build step and no server code: the page is one HTML file styled with the
Tailwind CDN. The site is published with GitHub Pages from the main branch.

== Page ==

index.html       Navy, ivory and brass; Cormorant Garamond and Manrope,
                 self-hosted. Hero film, track record, about, projects,
                 expertise, facts, and a contact section with an enquiry form.

== Run it locally ==

Serve the folder, then open http://localhost:8000:

  python -m http.server 8000

An internet connection is needed: Tailwind loads from its CDN.

== Enquiry form ==

Not connected. Nothing is sent anywhere: the form checks a name was entered,
then says the preview doesn't send. Connect it to a real endpoint before
launch.

== Logo ==

assets/img/logo.jpeg is the only logo, used in the header, the footer and as
the favicon. It is a 1024px square with wide margins, so the .tmk-logo class
in index.html crops it to the artwork. If the file is replaced with one of a
different size or framing, update the crop numbers in that class.

== Files ==

assets/fonts/      Cinzel, Cormorant Garamond and Manrope (woff2) and licences
assets/img/        logo.jpeg
assets/img/film/   Stills used on index.html
assets/video/      The films the page plays, with their poster frames
style.css          @font-face rules only; the page doesn't link to it

== Videos ==

The page plays web-sized copies, made from full-size masters:

  assets/video/tmkhan-aerial-landscape.mp4  1920×1080, 25 fps, ~3 Mbps
      from "top view 1080p.mp4" (339 MB)
  assets/video/tmkhan-portrait.mp4           720×1280, 25 fps, ~2 Mbps
      from "For SMD.mp4" (130 MB)

The masters are not in git (they are listed in .gitignore). Keep them backed
up somewhere else, such as a shared drive.

Both are muted with no audio track, and have their index at the front of the
file so playback starts before the download finishes. They are stored as
regular git files, not Git LFS: GitHub Pages serves LFS files as pointer
text, so the films would not play. GitHub rejects any file over 100 MB.

To replace a film, re-encode the master to the same settings, for example:

  ffmpeg -i "top view 1080p.mp4" -vf scale=1920:1080 -r 25 -c:v libx264 \
    -b:v 3M -an -movflags +faststart assets/video/tmkhan-aerial-landscape.mp4

then replace the matching -poster.jpg frame.

== Credits ==

Fonts: Cinzel, Cormorant Garamond and Manrope, SIL Open Font License 1.1
(assets/fonts/OFL-*.txt), self-hosted.
