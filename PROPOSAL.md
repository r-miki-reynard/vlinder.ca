## Current state
The live site at https://vlinder.ca was unreachable during the discovery phase. However, the repository vlinder.ca contains a static Jekyll site with the following:
- An index.md that describes Vlinder Software in generic terms.
- An about.md that provides a biography of Ronald Landheer-Cieslak.
- The site does not currently include any dynamic content, blog integration, or detailed sections on expertise, standards, patents, etc.

## Proposed changes
1. Complete redesign as a React TypeScript SPA
   Description: Replace the static site with a single-page application using React 18+, TypeScript, and the same toolchain and styling as the DoXchange repository.
   Rationale: To create a modern, maintainable, and scalable site that can integrate dynamic content (like RSS feeds) and reflect the professional image of Vlinder Software.
   Measurable success criterion: The SPA loads at https://vlinder.ca within 3 seconds on a simulated 4G connection, passes Lighthouse audits (performance, accessibility, SEO >=90), and has zero TypeScript errors in strict mode.

2. Professional hero and bio section
   Description: Introduce a hero section with a headline positioning Vlinder Software as a specialist firm, and a bio section detailing Ronald's background, including his founding year, engineering focus, standards body roles, and patent holder status.
   Rationale: The current site does not mention Ronald at all. The new site must highlight the expert behind the firm.
   Measurable success criterion: The hero section contains "Vlinder Software" and a meaningful tagline (not generic). The bio section names Ronald Landheer-Cieslak and mentions at least three of his standards roles.

3. Expertise domains (five tiles or cards)
   Description: Surface five core practice areas (Embedded Systems & Firmware, OT/ICS Cybersecurity, Post-Quantum Cryptography, DevSecOps & Cloud, Protocol Standards) as tiles or cards, each linking to relevant blog posts.
   Rationale: To immediately communicate the firm's specializations to visitors.
   Measurable success criterion: All five expertise tiles are present and each links to at least one blog post.

4. Standards leadership section
   Description: A dedicated section listing Ronald's standards body roles (DNP Users Group Technical Committee Vice-Chair, Cybersecurity Task Force Chair, etc.) with 2-3 notable contributions per role.
   Rationale: To highlight Ronald's leadership and expertise in industry standards.
   Measurable success criterion: The standards section lists at least four standards body roles.

5. Patents section
   Description: Card-based listing of all six patents from the CV, each with title, US patent number, co-inventors, and one-line abstract, linked to USPTO.
   Rationale: To showcase Ronald's innovative contributions.
   Measurable success criterion: All six patents are listed with correct title and patent number.

6. Blog feed aggregator
   Description: Display recent posts from both RSS feeds (rlc.vlinder.ca and applied-paranoia.com) in a unified, chronologically-sorted list with source attribution, showing 10 most recent posts.
   Rationale: To keep the site content fresh and demonstrate active thought leadership.
   Measurable success criterion: The blog feed displays at least five posts from each of the two blogs, sorted by date descending, with working links and source badges.

7. Services section
   Description: Restructure the service offering into clear consulting engagement types (Protocol & Standards consulting, OT/ICS cybersecurity assessment and design, Post-quantum migration consulting, Embedded firmware development, DevSecOps program design) and retain the existing "quality philosophy" copy.
   Rationale: To make it easier for potential clients to understand the firm's offerings.
   Measurable success criterion: The services section clearly outlines the five engagement types and includes the quality philosophy.

8. Contact / engagement section
   Description: Provide contact information (email, GitHub, Bluesky, blog links) and note availability for selective consulting engagements.
   Rationale: To make it easy for interested parties to get in touch.
   Measurable success criterion: The section includes a mailto: link for rlc@vlinder.ca, links to GitHub and Bluesky, and blog links.

9. Infrastructure
   Description: Deploy the SPA to S3 + CloudFront (or equivalent existing module from terraform-modules), with CI/CD via GitHub Actions, preserving the existing DNS for vlinder.ca.
   Rationale: To ensure a reliable, scalable, and secure deployment following existing patterns.
   Measurable success criterion: `terraform plan` produces no errors, `terraform apply` deploys the SPA to the correct S3 bucket/CloudFront distribution, and https://vlinder.ca resolves to the deployed SPA.

## Out of scope
- CMS, admin interface, or authentication
- French translation (English-first; bilingual pass is a future iteration)
- Dark/light mode toggle (pick one coherent theme)
- Custom email handling or backend contact form
- DoXchange platform integration
- Analytics or tracking scripts
- Blog post authoring or syndication (read-only aggregation only)
- Modifying rlc.vlinder.ca or applied-paranoia.com themselves