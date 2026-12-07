<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to set up and run an Express application with nodemon.

## Create a project

In Git Bash (Windows) or Terminal (macOS), navigate to your lectures folder. Create an empty GitHub repository named `men-stack-crud-app-fruits`, then clone it using the URL from GitHub.

Replace `YOUR_REPOSITORY_URL` with your own clone URL. 

```bash
cd ~/code/ga/lectures
git clone YOUR_REPOSITORY_URL
```

Navigate into your cloned repository, initialize a node project and install our first dependencies:

```bash
cd men-stack-crud-app-fruits
npm init -y
npm i express ejs morgan
```

Create the necessary folders and files for getting started, **including** a `.gitignore` file, which will ensure we don't save our node_modules or sensitive data to GitHub.com:

```bash
mkdir -p views/fruits views/partials
touch server.js views/home.ejs views/partials/nav.ejs .gitignore
```

Open VSCode:

```bash
code .
```

In `.gitignore`, add:

```text
node_modules
.env
```

## Start our server

Start with the Express and form middleware we already know. We will also use **Morgan** to log incoming requests in our terminal.

```js
// server.js
const express = require('express')
const morgan = require('morgan')
const app = express()

app.use(morgan('dev'))
app.use(express.urlencoded({ extended: false }))

app.get('/', (req, res) => {
  res.send('Our Fruits app is running!')
})

app.listen(3000, () => {
  console.log('Listening on port 3000')
})
```

`app.use(morgan('dev'))` logs each request’s method, URL, status code, and response time. `'dev'` selects a short, readable log format.

Use the nodemon command from Intro to Express. Run it from the folder containing `server.js`:

```bash
nodemon server.js
```

Visit [http://localhost:3000](http://localhost:3000). Confirm that the message appears and the terminal says `Listening on port 3000`.


We will add a stylesheet after building our homepage.
