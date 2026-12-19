# Adarsh Jain — Developer Portfolio

The portfolio is a self-contained `index.html` with embedded styling, JavaScript and profile photo. Open it directly in a browser for local preview.

## Deploy

### Vercel

Import this GitHub repository into Vercel, select the **Other** framework preset and use the repository root. The included `vercel.json` builds the static output into `dist`. Set the production branch to `main` and keep Git deployments enabled.

### Render

Connect the repository as a Blueprint using `render.yaml`, or create a Static Site with branch `main`, build command `mkdir -p dist && cp index.html dist/index.html` and publish directory `dist`. Enable automatic deploys for an existing site.

Push changes to `main` to trigger a new deployment on connected services. No container or runtime server is required.
