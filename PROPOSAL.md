## Current state
- vlinder.ca is a static Jekyll site hosted via GitHub Pages (inferred from Jekyll generator in feeds)
- Homepage contains generic service descriptions for Vlinder Software consultancy
- No clear representation of Ronald Landheer-Cieslak's expertise, publications, standards body work, or patents
- Two active blogs are separate Jekyll sites:
  - Making Life Easier (software engineering): https://rlc.vlinder.ca
  - Applied Paranoia (cybersecurity): https://applied-paranoia.com
- Blogs show recent activity (posts through June 2026)
- Current site lacks integration with blogs, CV/resume content, and professional credentials
- Technology stack appears to be Ruby/Jekyll based on Gemfile presence

## Proposed changes
1. Replace static Jekyll site with React TypeScript SPA
   - Rationale: Modernize technology stack to match DoXchange patterns, enable richer interactivity and easier maintenance
   - Success criterion: Lighthouse performance score >90, Core Web Vitals pass, zero TypeScript errors in build

2. Implement comprehensive "About" section showcasing Ronald's expertise
   - Rationale: Transform site from generic consultancy placeholder to authoritative expert profile
   - Success criterion: All CV/resume content (bio, standards roles, publications, presentations, patents) displayed and verifiable

3. Integrate both blogs into SPA with unified navigation
   - Rationale: Provide seamless access to Ronald's thought leadership from main site
   - Success criterion: Blog posts accessible via client-side routing, latest 5 posts shown on homepage, full-text search functional

4. Implement responsive design with accessibility compliance
   - Rationale: Ensure site works across devices and meets WCAG 2.1 AA standards
   - Success criterion: Lighthouse accessibility score >90, manual testing confirms keyboard navigation and screen reader compatibility

5. Set up automated testing and CI/CD matching DoXchange and vln-devsecops standards
   - Rationale: Ensure code quality, test coverage, and deployments follow organizational best practices
   - Success criterion: Vitest/RTL unit tests pass, E2E tests with Playwright/Cucumber.js pass, linting rules from guidance repo satisfied

## Out of scope
- E-commerce functionality or payment processing
- User authentication systems (site remains public informational)
- Custom backend API development (content sourced from existing blogs via RSS/XML or build-time generation)
- Multi-language translation beyond English
- Integration with external systems beyond the two specified blogs
- Logo or visual brand redesign (will use existing Vlinder Software branding)