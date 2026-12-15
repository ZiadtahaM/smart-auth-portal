# Smart Login System

Three linked pages that practise a sign-up / sign-in flow in plain JavaScript: a login page, a sign-up page, and a home page that only opens for a session the browser remembers.

## What is in here

- `index.html` - login.
- `signup.html` - registration: name, email, password.
- `home.html` - the page after signing in.
- `js/login.js`, `js/signup.js`, `js/home.js` - the flow, using `localStorage`.
- `css/`, `imgs/`, `webfonts/`, `js/bootstrap*.js`, `js/jquery.min.js` - Bootstrap and jQuery, vendored.

## What it does

Sign-up writes the account into `localStorage`; login checks the email and password against what is stored; `home.html` reads the stored session and sends a visitor back to the login page if there is none.

## What it is not

There is no server, no database, and no real authentication: the credentials sit in the browser's `localStorage` in plain text. It is a front-end exercise in form handling and page guards, and it should not be used to protect anything real.

## Running it

Open `index.html`. Use the sign-up page first, then sign in.
