# sapldatabase80

A single-page web application for displaying and printing sales invoices.

- `index.html` is the whole program. GitHub Pages publishes it from the `main` branch.
- The program contains no business data. Data is read from a separate `data` folder whose files are
  encrypted in the administrator's browser before they are stored (AES-256-GCM, keys derived from each
  user's password with PBKDF2).
- Where that folder is, is set by `DATA_URL` in `index.html`: a folder beside the page (`data/`) or the
  full address of a folder in a storage bucket.

## Companies

The website can hold several companies. Each company has a short **company code** (typed at login, or given in the
address as `?c=CODE`), its own users, its own data key and its own invoice layout. The users of one company cannot open
the files of another, one browser window works with one company only, and reports whose company PAN differs from the
company's own are refused.

## Files in the data folder

Every file name starts with the company code (`CODE`).

| File | Content |
|---|---|
| `CODE.users.json` | One entry per user: the data key of the company, locked with that user's password |
| `CODE.manifest.bin` | Company name, PAN, invoice layout, branch addresses and the list of periods (encrypted) |
| `CODE.p-….bin` | One period of imported data (compressed and encrypted) |

Logging in with a company code that does not exist yet offers the set-up of a new company, which creates the first two
files.
