# The Arcane Atlas

A standalone static website for a branching fantasy campaign map generator and weighted card-rarity reward oracle.

## Run locally
Open `index.html` in a modern browser.

## Deploy to Vercel
1. Create a GitHub repository named `arcane-atlas`.
2. Upload `index.html` to the repository root.
3. In Vercel, choose **Add New → Project** and import `dowg11/arcane-atlas`.
4. Leave the framework preset as **Other**. No build command is needed.
5. Set the output directory to `.` if prompted, then deploy.

The site is static HTML/CSS/JavaScript and does not require environment variables or a server.

## Card rewards
Use the Card Rewards tab to generate three rarity-only card reward results. Adjust Common, Uncommon, Rare, and Mythic relative weights independently. Switching between tabs preserves the current expedition; the current run is also saved in the browser session.
