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

Full setup guide from Claude:

Step 1 — Get a GitHub token

Go to github.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
Click Generate new token (classic)
Check only the gist scope
Copy the token (you won't see it again)

Step 2 — Deploy to GitHub Pages

Create a new GitHub repo (e.g. tasks)
Upload index.html to the repo root
Go to repo Settings → Pages → Source: Deploy from branch → branch: main → folder: / (root)
Your app will be live at https://yourusername.github.io/tasks

Step 3 — Connect Gist sync (first device)

Open your app URL
The setup modal appears — paste your token and leave Gist ID blank
Click Connect & sync — it auto-creates a secret Gist and shows you the Gist ID in a popup
Copy and save that Gist ID — you'll need it for other devices

Step 4 — Connect other devices

Open the same URL on another device
Click ⚙ Settings in the top bar
Enter the same token + the Gist ID from Step 3 → Connect
