# Getting the Methodist Church of SA — Zondi website live

This site is built so that anyone on your team can update the text and
upcoming events later, without touching code. Follow these steps in order.

## 1. Put the files on GitHub (free)

1. Go to github.com and create a free account (if you don't have one).
2. Click **New repository**, name it something like `methodist-zondi-website`, set it
   to **Public** or **Private** (either works), and create it.
3. On the new repo page, click **uploading an existing file** and drag in
   every file/folder from this project (`index.html`, `admin/`, `content/`).
4. Commit the files to the `main` branch.

## 2. Deploy on Netlify (free)

1. Go to netlify.com and sign up (you can sign in with your GitHub account).
2. Click **Add new site → Import an existing project**.
3. Choose GitHub, then select your website repo.
4. Leave the build settings blank (there's no build step — it's plain
   HTML) and click **Deploy**.
5. In a minute or two, your site will be live at a URL like
   `random-name-1234.netlify.app`. You can rename this in
   **Site settings → General → Site details → Change site name**.

## 3. Turn on the editor (Decap CMS) for your team

1. In Netlify, go to **Site settings → Identity** and click **Enable Identity**.
2. Under **Identity → Services**, enable **Git Gateway**.
3. Under **Identity**, click **Invite users** and enter the email of anyone
   who should be able to edit the site (a pastor, admin assistant, etc.).
   They'll get an email to set a password.
4. They can now go to `yoursite.netlify.app/admin`, log in, and edit:
   - the welcome text
   - service times
   - upcoming events (add, remove, or edit any event — no code)
   - the footer contact info
   Clicking **Publish** updates the live site automatically within a minute.

## 4. Connect your real domain (e.g. methodistzondi.org)

1. Buy a domain if you don't have one (Namecheap, Google Domains, etc.) —
   usually $10–20/year.
2. In Netlify: **Domain settings → Add a custom domain**, enter your domain.
3. Netlify will show you DNS records to add at your domain registrar
   (usually just changing the nameservers, or adding an A record + CNAME).
4. Once DNS updates (can take a few hours), your site will be live at your
   real church domain with free HTTPS automatically enabled.

## Notes

- `content/site-content.json` holds all the editable text/events — this is
  what the `/admin` editor actually changes.
- If you ever want to add more service times or events, use **Add** inside
  the admin editor's list fields — you're not limited to the starting three.
- The site has no database or moving parts beyond this — it's fast, free
  to host, and very hard to break.
