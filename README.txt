MUSIC TIMELINE CHALLENGE — QUICK SETUP

WHAT'S INCLUDED
- index.html: mobile game page
- games.json: 18 songs and fixed challenge assignments (9 of each, shuffled)
- qr-print.html: generates printable QR codes after deployment
- audio/: put your 18 MP3 files here

AUDIO FILE NAMES (must match exactly)
song01.mp3 = Disco 82
song02.mp3 = Zara Sa Jhoom Loon Main
song03.mp3 = Neele Neele Ambar Par
song04.mp3 = Jimmy Jimmy Aaja Aaja
song05.mp3 = Yeh Vaada Raha
song06.mp3 = O O Jaane Jaana
song07.mp3 = Tumse Milne Ki Tamanna Hai
song08.mp3 = Chura Ke Dil Mera
song09.mp3 = Saathiya Tune Kya Kiya
song10.mp3 = Naag – Jazzy B
song11.mp3 = Yeh Shaam Mastani
song12.mp3 = Zindagi Ek Safar Hai Suhana
song13.mp3 = I Want It That Way
song14.mp3 = As Long As You Love Me
song15.mp3 = Beat It
song16.mp3 = Black or White
song17.mp3 = Mitran De Boot
song18.mp3 = Love Dose

FASTEST DEPLOYMENT
1. Add the 18 MP3 files into the audio folder using the exact filenames above.
2. Upload the whole music_game_site folder to a static web host such as Netlify Drop (https://app.netlify.com/drop).
3. Once the host gives you a public HTTPS URL, open qr-print.html locally in a browser.
4. Paste the public URL, generate the 18 QR codes, and print.
5. Test at least one code of each challenge type and verify every audio file loads.

IMPORTANT
- The QR codes cannot be finalized until the site has a public URL.
- The MP3 files must be audio you have permission to use. The site does not fetch songs from Spotify/YouTube.
- This is a static site; no accounts or database are needed.
- The challenge assignment is fixed in games.json. It is randomized once, not on every scan.
- The BEFORE/AFTER answer is calculated against the year drawn from the jar. If the sticky-note year equals the song year, the page reports a match.
