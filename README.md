# HartQuiz Website

A static promotional website for **HartQuiz**, the Windows quiz builder formerly known as EZQuizTaker. The site presents the app's features, Creator and Client editions, release status, support contact, and links to other Hartsoft applications.

**Live site:** https://hartquiz.hartsoft.us/

## Features

The page describes HartQuiz capabilities including:

- Up to 3,000 multiple-choice questions with up to 6 choices each
- One to three clickable images per question
- Randomized question order and random question draws
- Configurable timers, attempt limits, and passing scores
- Password-protected standalone quiz packages
- CSV quiz import and export
- Printable, savable, and SMTP-emailable quiz results
- Separate Creator and Client Only Windows editions

## Project Structure

```text
.
├── index.html  # Complete page markup, styles, and support-email script
├── CNAME       # Custom GitHub Pages domain
├── VERSION     # Current displayed HartQuiz version
└── .gitignore  # Excludes legacy CGI files
```

This project has no package manager, build step, or runtime dependencies. All HTML, CSS, and JavaScript are contained in `index.html`.

## Local Preview

Because the site is a single static file, it can be opened directly in a browser. For a more accurate local preview, serve the repository root with any local HTTP server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Deployment

The repository is configured for **GitHub Pages** through the `CNAME` file:

```text
hartquiz.hartsoft.us
```

For GitHub Pages deployment:

1. Push changes to the repository's default branch.
2. In the repository settings, enable GitHub Pages for that branch.
3. Keep `CNAME` unchanged unless the custom domain is intentionally changed.
4. Configure the corresponding DNS CNAME record to point to GitHub Pages.

No build command or generated output directory is required.

## Editing

- Update page content and layout in `index.html`.
- Edit version information in `VERSION` when a new HartQuiz release is documented.
- The support button opens `mailto:support@hartsoft.us` without displaying the address directly in the page source.
- The site is responsive and includes styles for desktop and mobile widths.

## About HartQuiz

HartQuiz is the updated name for EZQuizTaker and is developed by Jessica Hartmann under Hartsoft.us. Public downloads are not yet enabled on the site; the download section is intended to become available when the app is released.

## License

No license file is currently included in this repository. Copyright and usage rights are retained by Jessica Hartmann and Hartsoft.us unless a license is added explicitly.
