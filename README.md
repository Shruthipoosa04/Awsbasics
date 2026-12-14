# Personal Portfolio — AWS S3 Static Website Learning Project

A responsive, static personal portfolio built with HTML, CSS and vanilla JavaScript. This repository is a practical front-end project and a learning exercise for understanding how static websites can be hosted using Amazon S3.

## Project status

**Website source code: implemented.**  
**AWS S3 deployment: not completed.**  
This repository does not claim that the site is currently hosted on AWS.

## Features

- Responsive layout for desktop, tablet and mobile
- About, skills, projects and contact sections
- Mobile navigation menu
- Automatically updated copyright year
- Semantic HTML and basic accessibility attributes
- No build tools or external JavaScript libraries required

## Tech stack

- HTML5
- CSS3
- JavaScript (vanilla)
- AWS S3 static website hosting concepts (learning)

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser.
3. Replace the sample email address (`your.email@example.com`) in `index.html` with your own email address.
4. Update the profile text, skills and project descriptions so they accurately reflect your current experience.

## Suggested AWS S3 learning workflow

The following is a deployment plan for learning purposes; it has **not** been performed as part of this repository yet.

1. Create an S3 bucket with a globally unique name.
2. Upload `index.html`, `style.css` and `script.js`.
3. Review the S3 static website hosting configuration.
4. Learn how S3 Block Public Access and bucket policies affect public website access. Do not change account-wide security settings without understanding the consequences.
5. For a real public deployment, follow current AWS documentation and use an appropriate secure hosting setup. Consider CloudFront with a private S3 origin for production rather than exposing the bucket directly.
6. Test the website URL and document the actual configuration and results.

## Basic architecture

```text
Visitor's browser
       |
       | HTTPS (recommended with CloudFront)
       v
Amazon CloudFront (optional production layer)
       |
       v
Amazon S3 bucket
       |
       +-- index.html
       +-- style.css
       +-- script.js
```

For local development, the browser loads these files directly from your computer. The AWS architecture above describes a possible hosting design, not a live deployment.

## Repository structure

```text
aws-static-portfolio/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Learning outcomes

- Structure a multi-section static website with HTML
- Style responsive layouts with CSS Grid and Flexbox
- Add simple interactive behavior with JavaScript
- Understand the role of object storage in static website hosting
- Identify the basic roles of S3, CloudFront and access permissions

## Author

Shruthi Poosa  
GitHub: https://github.com/Shruthipoosa04
