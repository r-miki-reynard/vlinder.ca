## Current state

The current vlinder.ca site is a static Jekyll site hosted via GitHub Pages (inferred from the presence of _config.yml, Gemfile, and the repository structure). The site consists of:
- A homepage (index.md) describing Vlinder Software's services and tagline "Making Life Easier".
- An about.md page.
- Assets directory containing PDFs (invoices, quotes).
- A blog subdomain at https://rlc.vlinder.ca (software engineering blog) and another at https://applied-paranoia.com (cybersecurity blog), both also Jekyll-based.
- The site does not reflect the founder's depth of expertise, standing in international standards bodies, publication record, or active blog presence.
- The site reads as a placeholder and lacks integration of the two active blogs.

## Proposed changes

1. **Redesign as a React TypeScript SPA**
   - Description: Replace the static Jekyll site with a single-page application built with React 18+ and TypeScript.
   - Rationale: The spec requires a React TypeScript SPA to accurately represent the firm and person, integrate blogs, and follow frontend conventions from the DoXchange repository.
   - Measurable success criterion: The site builds and runs as a SPA using React 18+, TypeScript strict mode, and routing via React Router v6. The bundle size is reasonable (<2MB gzipped) and Lighthouse performance score >90.

2. **Match DoXchange frontend conventions exactly**
   - Description: Adopt the exact same frontend stack as DoXchange frontend: Vite as build tool, Emotion (@emotion/react and @emotion/css) for styling, Vitest + React Testing Library for component testing, ESLint with react-hooks and react-refresh plugins, and React Router DOM v6 for routing.
   - Rationale: The spec explicitly states to match DoXchange exactly for tech stack, styling, testing, linting, and routing. Our investigation shows DoXchange uses these specific technologies.
   - Measurable success criterion: The package.json mirrors DoXchange frontend's dependencies and scripts. The src/ structure follows DoXchange frontend conventions. Tests pass with Vitest and React Testing Library. Linting passes with the same ESLint configuration as DoXchange frontend.

3. **Integrate both active blogs**
   - Description: Fetch and display the five most recent posts from each blog (https://rlc.vlinder.ca/feed.xml and https://applied-paranoia.com/feed.xml) on the homepage or a dedicated blog section.
   - Rationale: The spec requires integrating the two active blogs to showcase the founder's thought leadership.
   - Measurable success criterion: The SPA displays at least five recent blog posts from each source with title, date, and summary. Clicking a post navigates to the original blog URL.

4. **Showcase founder expertise**
   - Description: Include sections for the founder's bio, standards body roles (DNP TC, DNP CSTF, IEC TC57, IEEE), publications, presentations, patents (all six), and technology expertise, sourced from the provided CV (resume.pdf).
   - Rationale: The current site does not reflect the founder's depth of expertise; the spec requires using the CV as the canonical source.
   - Measurable success criterion: The SPA contains a dedicated "About" or "Expertise" page that lists all standards roles, publications, presentations, and patents with descriptions.

5. **Follow guidance repo prescriptions**
   - Description: Adhere to linting rules, commit message conventions, branch strategy, PR conventions, test coverage requirements, and any BDD tooling specified in the vln-devsecops/guidance repository.
   - Rationale: The spec requires following everything the guidance repo prescribes.
   - Measurable success criterion: CI/CD pipeline (if any) enforces the guidance repo's linting and test coverage. Commit messages follow the conventional format. Branch strategy matches (e.g., main, feature/*). PR templates are used.

6. **Use existing SPA hosting terraform module**
   - Description: Use the existing static_site module in vln-devsecops/terraform-modules/modules/aws/static_site which provisions S3 + CloudFront for static site hosting, following the style of existing modules in the repository.
   - Rationale: The spec requires identifying and using an existing hosting module or proposing a minimal one. Our investigation found an appropriate existing module.
   - Measurable success criterion: The terraform configuration uses the existing aws/static_site module and can deploy the SPA to a static site host (S3 + CloudFront).

## Out of scope

- **E-commerce functionality**: The site is purely informational and does not require shopping cart, payment processing, or user accounts.
- **Multi-language support**: While i18next is used in DoXchange, the initial implementation will focus on English content only.
- **Advanced user personalization**: No user login, preferences, or personalized content recommendations.
- **Complex animations or game-like interactions**: The focus is on clear, professional presentation of information.
- **Integration with internal Vlinder Software tools**: The public site will not connect to internal project management or CRM systems.
- **Search engine optimization beyond basic meta tags**: While basic SEO will be implemented, advanced SEO strategies are not part of this scope.

## Deeper Dive Findings

- DoXchange frontend uses:
  - Build tool: Vite
  - Styling: Emotion (@emotion/react and @emotion/css)
  - Testing: Vitest + React Testing Library
  - Linting: ESLint with react-hooks and react-refresh plugins (see frontend/eslint.config.js)
  - Routing: React Router DOM v6
  - TypeScript: strict mode enabled
- Terraform modules: Found an existing static_site module in modules/aws/static_site that provisions S3 + CloudFront for static site hosting.
- Guidance repo: Emphasizes conventional commits, branch protection, and PR reviews. Linting is done via GitHub Actions (ci_lint_markdown.yml) but we note that the DoXchange frontend uses its own ESLint config; we will align with the guidance repo's expectations for commit messages and branch strategy.

These findings have been incorporated into the Proposed changes above.

## Deeper Dive Findings

- DoXchange frontend uses:
  - Build tool: Vite
  - Styling: Emotion (@emotion/react and @emotion/css)
  - Testing: Vitest + React Testing Library
  - Linting: ESLint with react-hooks and react-refresh plugins (see frontend/eslint.config.js)
  - Routing: React Router DOM v6
  - TypeScript: strict mode enabled
- Terraform modules: Found an existing static_site module in modules/aws/static_site that provisions S3 + CloudFront for static site hosting.
- Guidance repo: Emphasizes conventional commits, branch protection, and PR reviews. Linting is done via GitHub Actions (ci_lint_markdown.yml) but we note that the DoXchange frontend uses its own ESLint config; we will align with the guidance repo's expectations for commit messages and branch strategy.

These findings have been incorporated into the Proposed changes above.
