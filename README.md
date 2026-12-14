# Personal Portfolio — AWS S3 Static Website Learning Project

<<<<<<< HEAD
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
=======
A responsive personal portfolio built with **HTML, CSS and vanilla JavaScript**. This repository is prepared as a beginner cloud-learning project: it includes the website source, an AWS reference architecture, and a place to store genuine learning-lab evidence.

> **Project status:** The website was checked locally. This repository does not by itself prove an AWS deployment. Add a real S3 endpoint and lab screenshots only after completing and verifying those steps in an AWS learning lab.

## Contents
>>>>>>> 7020bc26bc793061f8039df92a07d826104639b2

```text
aws-static-portfolio/
├── index.html
<<<<<<< HEAD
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
=======
├── styles.css
├── script.js
├── README.md
├── docs/
│   └── aws-architecture.svg
└── screenshots/
    └── README.md
```

## 1. Run the website locally

1. Download or clone this repository.
2. Open the folder in VS Code.
3. Open `index.html` in a browser, or run it with the VS Code Live Server extension.
4. Check the navigation, project descriptions, contact links and mobile layout.
5. Review all profile details and update anything that is inaccurate before making the repository public.

## 2. AWS architecture

![AWS static portfolio reference architecture](docs/aws-architecture.svg)

The intended learning architecture is:

1. A visitor opens the portfolio website in a browser.
2. Amazon S3 stores the static website files: `index.html`, `styles.css` and `script.js`.
3. S3 static website hosting serves those files through its website endpoint.
4. An administrator uses an authenticated AWS console session to manage the bucket.
5. AWS Identity and Access Management (IAM) controls which identities can perform administrative actions.

This is a **reference design**, not evidence that the AWS resources have already been created.

## 3. What is Amazon S3?

**Amazon Simple Storage Service (Amazon S3)** is AWS object storage. It stores files as objects inside buckets. For this project, the HTML, CSS and JavaScript files can be uploaded to an S3 bucket and configured for static website hosting. S3 can then serve the site's static assets to visitors.

S3 is suitable for static sites because this portfolio does not require a server-side application to generate each page. A static S3 website endpoint is not the same as a full production hosting architecture; the direct website endpoint does not provide HTTPS. A production design commonly places Amazon CloudFront in front of a private S3 origin to provide HTTPS and content delivery.

## 4. What is IAM?

**AWS Identity and Access Management (IAM)** manages identities and permissions in an AWS account. IAM policies specify which actions are allowed or denied on which resources. For example, an administrator may be given permission to upload website files to one specific bucket without receiving broad access to every AWS resource.

Follow the principle of **least privilege**: grant only the permissions needed for the task. Protect the root user, enable multi-factor authentication (MFA), do not share credentials, and do not commit access keys or secrets to GitHub. Do not create long-lived access keys just to complete this beginner exercise.

IAM administration and public website access are separate concerns: IAM controls authenticated users and services; a public static website may separately allow visitors to read the website objects. Never grant public write or delete access.

## 5. Suggested AWS learning-lab workflow

Only perform these steps in an AWS Educate, AWS Skill Builder, or other authorized sandbox/lab environment that you can access without incurring charges:

1. Open the S3 service and create a dedicated bucket in the lab's assigned region.
2. Upload `index.html`, `styles.css` and `script.js`.
3. If the lab instructions permit it, configure static website hosting and set `index.html` as the index document.
4. Follow the lab's prescribed access configuration. Do not disable security controls or make a bucket public outside a guided lab.
5. Open the provided website endpoint and verify that the site loads.
6. Review the IAM role or policy used by the lab and identify the allowed S3 actions.
7. Capture genuine screenshots with account IDs, email addresses, credentials and other private information hidden.

**Cost and safety:** Do not create a paid AWS account or deploy resources if you cannot accept possible charges. AWS free-tier terms and lab availability can change. Use a no-cost training sandbox and follow its cleanup instructions. Do not enable public access unless the lab explicitly requires it and you understand the implications.

## 6. Learning evidence

Add genuine screenshots to the `screenshots/` folder. Suggested evidence:

- S3 bucket created in the lab
- Static website hosting settings
- Website files uploaded
- IAM role/policy permissions relevant to the exercise
- Working S3 website endpoint, if deployment was completed

Do not add fabricated screenshots or describe a planned deployment as completed. If you only ran the site locally, state **“tested locally; AWS deployment pending.”** If you used GitHub Pages, state that it is hosted on GitHub Pages, not Amazon S3.

## 7. Publish the repository on GitHub

1. Sign in to GitHub and create a new **public** repository named `aws-static-portfolio`.
2. Do not initialize it with another README if you are uploading this complete folder.
3. In VS Code, open the project folder and use the Source Control panel to initialize Git, commit the files, and publish the branch; or run:

```bash
git init
git add .
git commit -m "Add portfolio website and AWS learning documentation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/aws-static-portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If the repository already has a remote, check it with `git remote -v` before adding another one.

## 8. Optional free website preview

You can publish the static website using **GitHub Pages** if available for your repository. This provides a working public preview, but it is **GitHub Pages hosting, not AWS S3 hosting**. Keep that distinction clear in your placement application and README.

## 9. Project summary for a resume or application

**Personal Portfolio Website | HTML, CSS, JavaScript**  
Developed a responsive portfolio website to present technical skills, projects and certifications. Prepared an AWS S3 static-website reference architecture and documented object storage, website hosting concepts, IAM permissions and least-privilege security practices. *(Describe S3 deployment as hands-on only after completing and verifying an actual AWS lab.)*

## 10. Final verification checklist

- [ ] All personal details and project claims reviewed
- [ ] Website opens and works locally
- [ ] GitHub repository created and source pushed
- [ ] Architecture diagram visible in README
- [ ] S3/IAM explanations reviewed
- [ ] Genuine AWS lab screenshots added, if a lab was completed
- [ ] S3 endpoint added only after successful deployment
- [ ] No credentials, access keys or private account details committed
>>>>>>> 7020bc26bc793061f8039df92a07d826104639b2
