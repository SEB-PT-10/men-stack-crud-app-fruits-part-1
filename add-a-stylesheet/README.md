<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Add a Stylesheet</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to serve a CSS file from Express and link it to an EJS page.

## Give the browser our CSS file

We already know how to write CSS. In an Express app, the browser also needs a way to request the stylesheet from our server.

When the browser receives an HTML page, it reads the `<link>` tag and sends **another request** for the CSS file. However, placing a file inside our project does not automatically make it available to the browser. We need to tell Express which files it can send.

We group files such as **stylesheets, images, and browser JavaScript** in a folder usually named `public`. Then we add:

```javascript
app.use(express.static('public'))
```

This tells Express: **“When a request matches a file inside `public`, send that file to the browser.”** We do not need to write a separate route for each file.

For example, a file saved at `public/css/style.css` can be requested using:

```html
<link rel="stylesheet" href="/css/style.css">
```

Notice that `public` is not part of the URL.

> 💡 These are called **static files** because Express sends them as stored, without building their contents using EJS.

### 1. Create the file

Keep nodemon running. Open a second terminal in the same project folder and run:

```bash
mkdir public
touch public/style.css
```

The `public` folder holds files we want browsers to receive, such as CSS and images. Start with one visible change in `public/style.css`:

```css
body {
  background: #f8faf5;
}
```

### 2. Let Express serve the file

In `server.js`, add this below `express.urlencoded()` and above the routes:

```js
app.use(express.static('public'))
```

Save `server.js` and let nodemon restart. Open [http://localhost:3000/style.css](http://localhost:3000/style.css). You should see the CSS text. This confirms that Express can serve the file.

### 3. Link the stylesheet

In `views/home.ejs`, add this inside `<head>`, below `<title>`:

```html
<link rel="stylesheet" href="/style.css">
```

After receiving the page's HTML, the browser reads this link, requests the stylesheet and applies its CSS.

| File on our computer | URL requested by the browser |
| --- | --- |
| `public/style.css` | `/style.css` |

The URL starts from the site's root, so the same link will work on our later fruit pages. We leave `public` out of the URL because Express already uses that folder as the starting point for static files.

### 4. Confirm the connection

Refresh `/`. The background should now be pale green. If it is unchanged, check the stylesheet URL directly, then check the `<link>` in `home.ejs`.

## Add a few useful styles

Replace the contents of `public/style.css` with:

```css
/* public/style.css */
body {
  font-family: Arial, sans-serif;
  max-width: 900px;
  margin: 24px auto;
  padding: 0 16px;
  background: #f8faf5;
  color: #26382a;
}

nav {
  display: flex;
  gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid #cad8c6;
}

a {
  color: #28613d;
}

img {
  max-width: 100%;
  border-radius: 12px;
}

.hero {
  width: 100%;
  height: 320px;
  object-fit: cover;
}
```

These rules limit the page width, space out the navigation and give the homepage photo a consistent size. `object-fit: cover` fills the photo's box without stretching the image; some edges may be cropped.

Refresh `/` to check the result. As we build new EJS pages, include the same stylesheet link in each `<head>`. We will add small groups of CSS rules to this file as we need them.

📖 [Express: Serving static files](https://expressjs.com/en/starter/static-files/)
