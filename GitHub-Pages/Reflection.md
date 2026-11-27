# <img src="https://cdn.simpleicons.org/githubpages/222222" alt="GitHub Pages" width="28" height="28"> Reflection On The Use Of GitHub Pages

## STAR Method

### 1. Situation

The assessment required the digital portfolio to be published through GitHub Pages. The repository already contained the Markdown CV, STAR reflections, mock interview evidence and project information, but the assessor also needed a public website that presented the same evidence outside the normal repository file view.

The portfolio therefore needed a repeatable deployment process. Manual publication would make future updates harder to maintain, so the deployment had to rebuild automatically whenever the main portfolio content changed.

### 2. Task

My task was to publish the repository at a stable GitHub Pages URL and ensure that the deployed version reflected the content stored on the `main` branch. The deployment needed permission to build and publish the site while keeping the repository as the source of truth.

I also needed to verify that the public URL loaded successfully and that users could reach the GitHub account evidence, Markdown CV, reflections, interview evidence and selected projects from the published portfolio.

### 3. Action

I configured GitHub Pages for the repository and added a workflow at `.github/workflows/jekyll-gh-pages.yml`. The workflow runs on pushes to `main` and can also be started manually from GitHub Actions.

The build job checks out the repository, configures Pages, builds the Markdown content with Jekyll and uploads the generated `_site` folder as a Pages artifact. The deployment job then publishes that artifact to the protected `github-pages` environment. The workflow uses limited permissions for repository content, Pages deployment and identity-token authentication.

After deployment, I opened `https://ngwanatiyani.github.io/tiyaningwana/` and checked that the site returned successfully. I reviewed the student details, evidence headings, links to the CV and reflections, interview section, Pages evidence and both project entries. I retained clear relative links so that the repository and published site remain connected.

### 4. Result

The portfolio is now available from a stable public GitHub Pages address. The repository remains the source of truth, while GitHub Actions provides a repeatable build and deployment process for future changes.

This work improved my understanding of static-site publishing, workflow permissions, Jekyll builds, deployment artifacts and the relationship between source Markdown and a generated website. It also showed me the importance of verifying the public result instead of assuming that a successful commit automatically produces a usable site.

Future updates pushed to `main` can be rebuilt and published through the same workflow, which makes the portfolio easier to maintain as I complete new projects and gain more professional experience.

---

- [View The GitHub Pages Evidence](README.md)
- [Back To The Main Portfolio](../README.md)
