## Current state

The current site is a static Jekyll site with the following pages: index, about, software, news.

### Home page (index.md)

layout: page
permalink: /

### About page (about.md)

layout: default
title: About

### Software page (software.md)

layout: page
title: Software
permalink: /software/

### News page (news.md)

layout: news
permalink: /news/
title: News

## Proposed changes

Based on the project specification and discovery, the following changes are proposed:

1. **Complete redesign as a React TypeScript SPA**
   - Description: Replace the static Jekyll site with a single-page application using React 18+, TypeScript, and Vite (matching the DoXchange frontend pattern).
   - Rationale: The current site is a placeholder that does not reflect the founder's expertise, publication record, or active blog presence. A modern SPA will provide a dynamic, maintainable, and professional front door.
   - Measurable success criterion: Lighthouse performance score >90, accessibility score >90, and the site successfully integrates content from both blogs (rlc.vlinder.ca and applied-paranoia.com) and the founder's CV.

2. **Integrate the two active blogs**
   - Description: Fetch and display the 5 most recent blog posts from each blog (rlc.vlinder.ca and applied-paranoia.com) on the homepage or a dedicated blog section.
   - Rationale: The founder's expertise and thought leadership are demonstrated through these blogs. Integrating them keeps the site content fresh and authoritative.
   - Measurable success criterion: Blog posts are rendered correctly with title, date, summary, and link to the original post. No broken links or missing data.

3. **Incorporate founder's CV and professional details**
   - Description: Use the provided resume.pdf to create an 'About' page that includes bio, standards body roles, publications, presentations, patents, and technology expertise.
   - Rationale: The current about page is minimal. The founder's distinguished career should be highlighted to establish credibility.
   - Measurable success criterion: The About page contains all sections from the CV and is professionally formatted.

4. **Follow existing frontend conventions and infrastructure patterns**
   - Description: Match the DoXchange frontend exactly in terms of toolchain (Vite, TypeScript, Eslint, Vitest), styling (CSS modules or Tailwind as per DoXchange), routing (React Router v6), and testing setup.
   - Rationale: Consistency with existing projects reduces cognitive load and leverages proven patterns.
   - Measurable success criterion: The project passes linting and tests without configuration changes, and the code style matches DoXchange.


## Out of scope

- **E-commerce functionality**: The site is purely informational and does not require shopping cart, payment processing, or user accounts.

- **Multi-language support**: While i18next is used in DoXchange, the initial implementation will focus on English content only.

- **Advanced user personalization**: No user login, preferences, or personalized content recommendations.

- **Complex animations or game-like interactions**: The focus is on clear, professional presentation of information.

- **Integration with internal Vlinder Software tools**: The public site will not connect to internal project management or CRM systems.

- **Search engine optimization beyond basic meta tags**: While basic SEO will be implemented, advanced SEO strategies are not part of this scope.

