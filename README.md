# Sriram Enterprises — website

A single-file static site, built for GitHub Pages. No build step, no external fonts, no scripts from other servers, no paid services.

Files:

- `index.html` — the home page. The one-pager: hero, About, Services, Projects, Work, Contact.
- `info.html` — the Education Corner, on its own page at `/info.html`. It carries the same header, footer and style block as the home page.

The two pages share one style block and one `SITE` block. A change to the look, or to a phone number, address or GSTIN, has to be made in both files.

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

## The Education Corner (`info.html`)

Bills and rules that affect the trades. Each entry gives the name, the exact stage it has reached, the date, one sentence on what it changes, and a link to the official source. The section shows an "as on" date, because bills move.

Rules for adding or changing an entry:

1. Official sources only: the Telangana Legislature, the department concerned, the Telangana Gazette, or PIB. No news reports, no blogs.
2. Write the stage exactly as the source shows it. Do not write "passed" or "in force" unless the source says so. If the source's assent or Gazette column is empty, say the record does not show it yet.
3. One plain sentence on what the change does.
4. Update the "as on" date in the `<span class="asof">` every time an entry is added or checked.
5. If an entry cannot be confirmed from an official source, leave it out.

The current entry is the Telangana Fire Service (Amendment) Bill, 2026, L.A. Bill No. 29 of 2026, with the Legislature's Bills and Acts page as its source.

## Tools on site (`info.html`)

The second section on the same page lists the instruments used on site, grouped electrical, plumbing and fire. Each one gives the name, one line on what it measures or does, and one line on where it is used. Model numbers and standards are left out on purpose: the page says what the tool does, not what to buy.

## Still to come from the company

1. Email address, if they want one shown (the contact row stays hidden until there is one)
2. More completed projects — name, location, scope, year
3. A company logo, if there is one (the site currently uses an "SE" monogram)
4. Confirmation that the four points under "How we work" are true for the company; they are written as commitments, not as history, but they still have to be promises the company will keep

## Publishing on GitHub Pages

1. Create a new repository, for example `sriram-enterprises`. Keep it public.
2. Upload `index.html` and `info.html` to the repository (Add file → Upload files, works from a phone).
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main`, folder `/ (root)` → Save.
4. Wait a minute or two. The site appears at `https://<github-username>.github.io/sriram-enterprises/`.

Every later change: edit the file in the repository, commit, and the same link updates.

## Live

The page is published. The draft banner and the noindex tag have been removed, so the site can be indexed and nothing on it says "draft".

## Image credits

- `assets/hero.jpg`, `assets/hero-1100.jpg` — banner photograph. Source: Pexels, photo 33706868, "Modern Control Room with Electrical Panels", by Shameer Vayalakkad Hydrose. Pexels licence: free to use, no attribution required. Kept here as the licence record only; it is not shown on the page. The image alt text on the page says it is a stock photograph, not a project photo. Swap the file if a real site photo becomes available.
