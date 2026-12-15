# TechBDI Website
![alt text](image.png)

The public website for Technology Beyond Disability Initiative (TechBDI), a Nigerian nonprofit advancing inclusive technology education, digital inclusion, and opportunities for persons with disabilities.

## Project contents

- **Pages:** `index.html`, `about.html`, `partners.html`, `gallery.html`, `contact.html`, program and event pages, blog pages, and individual team profiles.
- **Styles and scripts:** Site styles in `css/`, JavaScript in `js/`, and SCSS source files in `scss/`.
- **Assets:** Images and icons in `images/` and `fonts/`.
- **Search engine files:** `robots.txt` and `sitemap.xml`.
- **Contact form:** `send-message.php` handles form submissions.

This repository does not include a package manifest or a frontend build script. The HTML pages use the checked-in CSS, JavaScript, and vendor libraries directly.

## Preview locally

Open `index.html` with the VS Code Live Server extension and visit [http://127.0.0.1:5500/index.html](http://127.0.0.1:5500/index.html).

Live Server serves the static pages; it does not execute PHP. To test the contact form, use a PHP-enabled environment and configure the mail dependency described below.

## Contact form setup

`send-message.php` expects a `mail.php` file that configures PHPMailer and provides a `sendMail()` function. That file is not included in this repository. Provide the required mail configuration in the hosting environment, and do not commit credentials or secrets.

## Deployment

The repository includes `.cpanel.yml` with a cPanel deployment task that copies the site files to the configured hosting path. Confirm the hosting destination and required PHP mail configuration with the site administrator before deploying.
