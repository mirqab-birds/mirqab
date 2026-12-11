# مرقاب (Mirqab)

A three-page static site: a field log of birds recorded in Saudi Arabia. Built for the course "مبادئ برمجة صفحات الإنترنت" (Principles of Web Page Programming).

## Pages

- `index.html` — home: header, bird species, migration seasons, recording stations, footer
- `login.html` — sign in form
- `signup.html` — create account form

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000

## Built with

HTML5 and CSS3 only. No framework, no build step, no JavaScript.
Relative links everywhere, so it works straight from the repository root on GitHub Pages.
Fonts (Aref Ruqaa, IBM Plex Sans Arabic) are self-hosted in `assets/fonts/` and licensed under the SIL Open Font License.
Bird photos are from Wikimedia Commons under CC BY / CC BY-SA licenses; the credits line in the footer names the photographers.
