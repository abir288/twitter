Render-ready package
--------------------

This package 'Twitter_clone' is prepared for deployment on Render (Node.js) and also works for local testing.

What I added:
- package.json: ensured 'start' script = 'node server.js'
- .env: contains dummy placeholders (replace with real DB values on Render)
- README-RenderSetup.txt: this file

How to deploy on Render:
1. Push this repo to GitHub.
2. Create a free MySQL (e.g., Clever Cloud) and copy host/user/password/db.
3. Create a new Web Service on Render, connect GitHub repo.
   - Build command: npm install
   - Start command: npm start
4. Add Environment Variables on Render (from your DB provider):
   PORT=10000
   DB_HOST=your_mysql_host
   DB_USER=your_mysql_user
   DB_PASS=your_mysql_password
   DB_NAME=your_mysql_db
   JWT_SECRET=your_jwt_secret

Local testing:
1. unzip and run:
   npm install
   # replace .env values with local MySQL credentials, or use your root values
   node server.js
2. Open http://localhost:10000 (or PORT you set)

If server.js is not present or your project uses a different entry, edit package.json 'main' and 'scripts.start' accordingly.

Good luck — if you want, I can also prepare a GitHub-friendly repo (with .gitignore) or help push to GitHub.
