# BMW Features Comparator

A web application that allows users to compare features across different BMW car models using data from bimmer.work.

## Web app

https://bmw-feature-comparator.upliftingconch1.chatgpt.site/

## User wiki

https://github.com/ladovina/bmw_feature_comparator/wiki

## GitHub Pages Deployment Instructions

This application can be deployed to GitHub Pages by following these steps:

1. Create a new GitHub repository:
   - Go to [GitHub](https://github.com)
   - Click on the "+" icon in the top right corner and select "New repository"
   - Name your repository (e.g., "bmw-features-comparator")
   - Make it public or private as desired
   - Click "Create repository"

2. Push your code to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

3. Configure GitHub Pages:
   - Go to your repository on GitHub
   - Click on "Settings"
   - Scroll down to the "GitHub Pages" section
   - Under "Source", select "main" branch
   - Click "Save"

4. Access your deployed application:
   - After a few minutes, your application will be available at:
   - `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

## How It Works

- The application allows users to add BMW car equipment links from bimmer.work
- It extracts feature information and VIN numbers from these links
- Users can compare features across multiple cars
- Data is stored locally in the browser's localStorage
- A CORS proxy (corsproxy.io) is used to fetch data from bimmer.work

## Project Structure

- `index.html`: Contains the entire application (HTML, CSS, and JavaScript)
- `proxy.js`: A local proxy server for development (not used in the GitHub Pages deployment)
- `package.json`: Contains dependencies for the local development server

## Development

If you want to run the application locally with the proxy server:

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the proxy server:
   ```bash
   node proxy.js
   ```

3. Open `index.html` in a browser
