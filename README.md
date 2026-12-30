# AWS Cloud Practitioner (CLF-C02) study notes

115 AWS services explained in plain language, with clue words, diagrams and the services people mix up.

**[Open the site →](https://aws-cloud-practitioner-study-notes.vercel.app/)**

## What's inside

- **[Tree view](https://aws-cloud-practitioner-study-notes.vercel.app/clf-c02-tree.html).** The home page. Open a topic branch step by step, then click a service to see a diagram, a memory hook, its clue words, what it's confused with, how it's asked, and why the other options are wrong.
- **[Full notes](https://aws-cloud-practitioner-study-notes.vercel.app/clf-c02-notes.html).** Everything on one page:
  - a one-line list of services
  - a full entry for all 115
  - tables for the tricky choices, such as EC2 pricing, S3 storage classes and shared responsibility
  - old service names you may still see in practice exams
- **[Diagrams](https://aws-cloud-practitioner-study-notes.vercel.app/clf-c02-pictures.html).** A small diagram for every service, easily confused services side by side, and pictures for ideas like IAM, VPC and support plans.

Every page has search and follows your system's light or dark mode.

The numbers next to services in the full notes show how many of the 1142 practice questions I studied mention each one, including as a wrong option. The questions themselves aren't in this repo.

## Run locally

It's plain HTML with no build step. Clone the repo and open `index.html` in a browser.

```bash
git clone https://github.com/chaudharyShub/AWS-Cloud-Practitioner-Notes.git
cd AWS-Cloud-Practitioner-Notes
```

## Project structure

```
AWS-Cloud-Practitioner-Notes/
├── index.html              # opens the tree view
├── clf-c02-tree.html       # tree view
├── clf-c02-notes.html      # full notes
├── clf-c02-pictures.html   # diagrams
└── js/
    └── insights.js         # Vercel Web Analytics
```

## Deploy

Hosted on [Vercel](https://vercel.com) as a static site. Every push to `main` deploys to production.

## Credits

Icons in the diagrams are from [Lucide](https://lucide.dev) (ISC License).

These are personal study notes, not affiliated with or endorsed by AWS. AWS changes its services and prices, so check the [official exam page](https://aws.amazon.com/certification/certified-cloud-practitioner/) and the AWS docs for anything important.

## Made by

AWS Cloud Practitioner study notes is a **Shubham Works** project, made by [Shubham Chaudhary](https://shubhamworks.vercel.app/).

Also:

- [Git, Drawn Out](https://git-drawn-out.vercel.app/): a visual field guide to Git
- [CloudPrep](https://aws-cloud-prepare.vercel.app/): practice exams for three AWS certifications
- [Frontend Interview Prep](https://frontend-interview-prepare.vercel.app/): frontend interview questions with answers
- [All projects](https://shubhamworks.vercel.app/projects)
