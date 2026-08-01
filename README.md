# Substitute Goalie Request Form

A simple, mobile-friendly website for collecting substitute goalie requests.  
Designed to run on **GitHub Pages** (free static hosting).

**Formspree endpoint is already configured:** `https://formspree.io/f/mykrqbgk`

## Features
- Clean, modern form
- Collects name, contact info, team, date/time, location, sport, skill level, and notes
- Basic spam protection (honeypot field)
- Works on phones and desktops
- Submissions go to your email via Formspree

## How to put it online (3–5 minutes)

1. Create a new **public** GitHub repository (e.g. `sub-goalie` or `goalie-requests`).
2. Upload the `index.html` file (and this README if you want).
3. Go to the repository **Settings → Pages**.
4. Under “Source”, choose **Deploy from a branch**.
5. Select the `main` (or `master`) branch and `/ (root)` folder.
6. Click **Save**.

After a minute or two, GitHub will give you a public URL that looks like:  
`https://yourusername.github.io/your-repo-name/`

That’s it — the form is live and will send submissions to the email linked to your Formspree account.

## Recommended: Turn on CAPTCHA
In your Formspree dashboard → form settings, enable **CAPTCHA** (reCAPTCHA or Turnstile).  
This blocks most bots with almost no extra work.

## Customization ideas
- Change the header title and colors in the `<style>` section of `index.html`.
- Add your team logo.
- Add more fields (jersey size, pay rate, etc.).
- Point the form to a different service if you prefer.
