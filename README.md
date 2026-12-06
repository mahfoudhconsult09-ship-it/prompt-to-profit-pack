# Prompt-to-Profit Pack: Free Starter Edition

A free download page for online store owners. Visitors click one button, get a PDF with 25 copy-paste AI prompts and 3 ready templates, then see a popup inviting them to join the waitlist for the full pack.

## What is inside the PDF

- 5 product description prompts
- 5 email prompts (welcome, abandoned cart, post-purchase, win-back, newsletter)
- 5 ad copy prompts
- 5 SEO and AI-search prompts
- 5 customer reply prompts
- 3 ready-to-use templates (AI-friendly product description, FAQ block, abandoned cart email)

## Files

| File | What it does |
| --- | --- |
| `index.html` | The download page. Single file, no build step. Includes the signup popup. |
| `Prompt-to-Profit-Starter-Pack.pdf` | The free pack that the button downloads. |

## How the page works

1. The visitor clicks **Download the free pack**.
2. The browser downloads `Prompt-to-Profit-Starter-Pack.pdf`.
3. About one second later, a popup shows an embedded Google Form (name, email, one optional question).
4. Signups land in the linked Google Sheet.

## Deploy on Cloudflare Pages

1. In the Cloudflare dashboard, go to **Workers & Pages**, then **Create**, then **Pages**, then **Connect to Git**.
2. Select this repository.
3. Leave **Build command** empty and set **Build output directory** to `/`.
4. Click **Save and Deploy**.

Every push to `main` redeploys the site automatically.

## Editing

- **Change the PDF:** replace `Prompt-to-Profit-Starter-Pack.pdf` with a new file of the exact same name.
- **Change the form:** edit the `src` of the `<iframe id="formFrame">` and the fallback link in `index.html`.
- **Change the text or colors:** edit `index.html`. The colors are variables at the top of its `<style>` block.

## Contact

Made by Musa, a web designer in Abuja, Nigeria.
Questions: mahfoudhdigital006@gmail.com
