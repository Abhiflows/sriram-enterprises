# Sriram Enterprises — website

A single-file static site, built for GitHub Pages. No build step, no external fonts, no scripts from other servers, no paid services.

Files:

- `index.html` — the whole site. Upload this one file and it works.

## The one place to edit

Open `index.html` and look near the top, just after the `<title>`. There is a block marked `EDIT THIS BLOCK ONLY`:

```js
const SITE = {
  contact:     "P. Laxmi Narsimha",
  phone:       "+91 91828 17202",
  whatsapp:    "",
  email:       "",
  address:     "Shop No. 434, Laxmi White House, Kothapet, Hyderabad",
  gstin:       "36BYOPP0052Q2ZR",
  projects:    []
};
```

Type your details inside the quotes. Anything left as `""` keeps showing as an amber placeholder on the page, so it is obvious what is still missing. Nothing else in the file needs to be touched for normal updates.

`whatsapp` can be left empty — it then uses the phone number.

To add completed projects, fill the `projects` list like this:

```js
projects: [
  { title: "Office fit-out, Gachibowli", location: "Hyderabad",
    scope: "Electrical and plumbing for a four-floor office", year: "2026" },
  { title: "Hostel fire system", location: "Warangal",
    scope: "Fire alarm and hydrant system", year: "2025" }
]
```

The Completed works block currently shows one card, Ganapathi Silk Tower, written directly in the HTML. Adding entries to `projects` replaces that card with the list.

## Still to come from the company

1. Email address, if they want one shown (the contact row stays hidden until there is one)
2. More completed projects — name, location, scope, year
3. A company logo, if there is one (the site currently uses an "SE" monogram)
4. Confirmation that the four points under "How we work" are true for the company; they are written as commitments, not as history, but they still have to be promises the company will keep

## Publishing on GitHub Pages

1. Create a new repository, for example `sriram-enterprises`. Keep it public.
2. Upload `index.html` to the repository (Add file → Upload files, works from a phone).
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main`, folder `/ (root)` → Save.
4. Wait a minute or two. The site appears at `https://<github-username>.github.io/sriram-enterprises/`.

Every later change: edit the file in the repository, commit, and the same link updates.

## Live

The page is published. The draft banner and the noindex tag have been removed, so the site can be indexed and nothing on it says "draft".

## Image credits

- `assets/hero.jpg`, `assets/hero-1100.jpg` — banner photograph. Source: Pexels, photo 33706868, "Modern Control Room with Electrical Panels", by Shameer Vayalakkad Hydrose. Pexels licence: free to use, no attribution required. Kept here as the licence record only; it is not shown on the page. The image alt text on the page says it is a stock photograph, not a project photo. Swap the file if a real site photo becomes available.
