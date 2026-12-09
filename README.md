# sapldatabase80

A single-page web application for displaying and printing sales invoices.

- `index.html` is the whole program. GitHub Pages publishes it from the `main` branch.
- The program contains no business data. Data is read from a separate `data` folder whose files are
  encrypted in the administrator's browser before they are stored (AES-256-GCM, keys derived from each
  user's password with PBKDF2).
- Where that folder is, is set by `DATA_URL` in `index.html`: a folder beside the page (`data/`) or the
  full address of a folder in a storage bucket.

## Files in the data folder

| File | Content |
|---|---|
| `users.json` | One entry per user: the data key, locked with that user's password |
| `manifest.bin` | Company name, branch addresses and the list of periods (encrypted) |
| `p-….bin` | One period of imported data (compressed and encrypted) |

The first visit to a site without `users.json` starts the set-up, which creates the first two files.
