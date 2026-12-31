# Sriram Enterprises — website

A static site built for GitHub Pages. No build step, no external fonts, no scripts from other servers, no paid services.

Files:

- `index.html` — the home page. The one-pager: hero, About, Services, Projects, Work, Contact.
- `info.html` — the Education Corner, and the index of its articles.
- `electrical-instruments.html` — article: the basic instruments used by electrical contractors.
- `plumbing-fire-instruments.html` — article: the plumbing and fire instruments used on a site.
- `fire-service-bill.html` — article: the Telangana Fire Service (Amendment) Bill, 2026, and where it stands.
- `assets/site.css` — the styles for every page. One file, so a look change is made once.
- `assets/` also holds the banner photograph and the client logos.

Every page carries the same header and footer, and the same `SITE` block for the phone number, address and GSTIN. A change to one of those details has to be made in each page's `SITE` block.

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

`info.html` is the index. It lists the articles: a title, one line on what the article covers, and a link. Each article is its own page, flat at the root, and links back with "All articles".

To add an article: copy an existing article page, replace its title, description and body, keep the header and footer as they are, then add one `<li>` to the list in `info.html` with the title, the one line and the link.

Rules for an article, and for anything it says about a rule or a bill:

1. Official sources only for a rule or a bill: the Telangana Legislature, the department concerned, the Telangana Gazette, or PIB. No news reports, no blogs.
2. Write the stage exactly as the source shows it. Do not write "passed" or "in force" unless the source says so. If the source's assent or Gazette column is empty, say the record does not show it yet.
3. Plain words, short lines. No model numbers, and no standards unless they are quoted from the source.
4. Update the "as on" date on the bill article every time it is checked.
5. If something cannot be confirmed from an official source, leave it out.

The bill article is the Telangana Fire Service (Amendment) Bill, 2026, L.A. Bill No. 29 of 2026, with the Legislature's Bills and Acts page as its source.

## Still to come from the company

1. Email address, if they want one shown (the contact row stays hidden until there is one)
2. More completed projects — name, location, scope, year
3. A company logo, if there is one (the site currently uses an "SE" monogram)
4. Confirmation that the four points under "How we work" are true for the company; they are written as commitments, not as history, but they still have to be promises the company will keep

## Publishing on GitHub Pages

1. Create a new repository, for example `sriram-enterprises`. Keep it public.
2. Upload the page files and `assets/site.css` to the repository (Add file → Upload files, works from a phone).
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main`, folder `/ (root)` → Save.
4. Wait a minute or two. The site appears at `https://<github-username>.github.io/sriram-enterprises/`.

Every later change: edit the file in the repository, commit, and the same link updates.

## Live

The site is published. The draft banner and the noindex tag have been removed, so the site can be indexed and nothing on it says "draft".

## Image credits

- `assets/hero.jpg`, `assets/hero-1100.jpg` — banner photograph. Source: Pexels, photo 33706868, "Modern Control Room with Electrical Panels", by Shameer Vayalakkad Hydrose. Pexels licence: free to use, no attribution required. Kept here as the licence record only; it is not shown on the page. The image alt text on the page says it is a stock photograph, not a project photo. Swap the file if a real site photo becomes available.
