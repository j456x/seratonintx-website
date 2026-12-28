SERATONIN - band website
https://seratonin.band

Static site for SERATONIN, nu-metal out of Austin, TX. Plain HTML,
Tailwind from the CDN, and a little vanilla JS. No build step.
Hosted on Netlify, which deploys automatically on every push to main.


PAGES

index.html   Home: hero, EP player, about, shows, photo reel, videos,
             press teasers, booking, merch
epk.html     Electronic press kit: bio, contact, endorsement, venues,
             music, live videos, photos, logo downloads, stage plot
press.html   Reviews and media coverage


UPDATING THINGS

Shows
  Edit the `shows` list in the <script> at the bottom of index.html.
  One line per show:

    { date: "2026-12-12", venue: "The Tunnels", city: "Austin, TX",
      details: "Nu-Storm", ticketLink: "#" },

  Dates are YYYY-MM-DD. Past shows hide themselves automatically and
  the list sorts by date, so order doesn't matter. Leave ticketLink as
  "#" if there's no ticket page and the TICKETS button won't show.

Press teasers
  Three cards in the PRESS section of index.html, newest first.
  Each card is one link. The full write-ups live in press.html.
  When a new piece of press comes in, drop the oldest card from this
  row and put the new piece in its place. press.html keeps every piece.

Merch
  Cards in the MERCH section of index.html. Everything links out to
  Bandcamp, which handles checkout.

Reviews
  Cards in press.html. Copy an existing card to add a new one.

Record stores
  The logos under the EP player link to the CD listing at each store.
  Piranha doesn't list it online, so theirs goes to the homepage.


FILES

_headers           Netlify security headers. Any new embed (a new
                   video or music host) has to be added to the
                   Content-Security-Policy line or it won't load.
robots.txt
sitemap.xml
files/             Stage plot PDF
images/            Photos, logos, artwork
images/reel/       Photos for the scrolling reel on the home page


LINKS

Bandcamp    https://seratonintx.bandcamp.com
Spotify     https://open.spotify.com/album/39DzxeKQDVX33gTyhp5BV9
YouTube     https://www.youtube.com/@seratonin.bandtx
Instagram   https://instagram.com/seratonin.band
Booking     serotonin.live@gmail.com
