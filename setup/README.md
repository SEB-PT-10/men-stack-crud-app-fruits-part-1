<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to set up and run an Express application with nodemon.

## Create a project

In Git Bash (Windows) or Terminal (macOS), navigate to your lectures folder. Create an empty GitHub repository named `men-stack-crud-app-fruits`, then clone it using the URL from GitHub.

```bash
cd ~/code/ga/lectures
git clone YOUR_REPOSITORY_URL
cd men-stack-crud-app-fruits
npm init -y
npm i express ejs
mkdir -p views/fruits views/partials
touch server.js views/home.ejs views/partials/nav.ejs .gitignore
code .
```

Replace `YOUR_REPOSITORY_URL` with your own clone URL. In `.gitignore`, add:

```text
node_modules
.env
```

## Start our server

Start with the Express and form middleware we already know. We will add a stylesheet after building our homepage.

```js
// server.js
const express = require('express');
const app = express();

app.use(express.urlencoded({ extended: false }));

app.get('/', (req, res) => {
  res.send('Our Fruits app is running!');
});

app.listen(3000, () => {
  console.log('Listening on port 3000');
});
```

Use the nodemon command from Intro to Express. Run it from the folder containing `server.js`:

```bash
nodemon server.js
```

Visit [http://localhost:3000](http://localhost:3000). Confirm that the message appears and the terminal says `Listening on port 3000`.

> 💡 Keep nodemon running while we work. Saving a JavaScript file restarts the server automatically. Refresh the browser to see the result. Changes to EJS or CSS usually only need a browser refresh. To restart deliberately, type `rs` in the running nodemon terminal and press Enter. Use Ctrl+C to stop it.

Keep all new routes below the middleware and above `app.listen()`.

🎓 **You Do:** Change the home route's message and save. Watch nodemon restart, then refresh the browser. Explain how `express.urlencoded()` will help us read form submissions.
