# Random Server

Simple Node server that serves `index.html`. Works locally and on cloud hosts such as Render.

## Run locally

1. Install [Node 18+](https://nodejs.org/).
2. From the project directory run:
   ```bash
   npm install   # no dependencies, but sets up package-lock for deployment
   npm start
   ```
3. Open `http://localhost:3000` to verify the page loads.

## Deploy to Render (public URL)

1. Push this folder to a Git repository (GitHub, GitLab, etc.).
2. Sign in to [Render](https://render.com) → **New** → **Web Service** and connect the repo.
3. Set the environment:
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Render automatically provides the `PORT` env var the server now respects, so no extra configuration is needed.
5. Click **Create Web Service**; once the deploy succeeds, share the generated `https://...onrender.com` URL with your friend. Anybody with the link can load the HTML page from any network.
