# sapldatabase80

A single-page web application for displaying and printing sales invoices.

- `index.html` is the whole program. GitHub Pages publishes it from the `main` branch.
- The program contains no business data. All data is encrypted before it is stored (AES-256-GCM, keys derived from
  passwords with PBKDF2) and is only ever decrypted inside the browser of a logged-in user.

## Logins

- **Users** log in with a company code, a user ID and a password. They open the periods of their company and display
  and print its invoices. They cannot add, change or remove anything.
- The **Ultra Administrator** is the single login that sets up companies, adds data, keeps the users and changes any
  detail, for every company.

The website can hold several companies. Each has its own users, its own data key and its own invoice layout; the users
of one company cannot open the data of another, and one browser window works with one company only.
