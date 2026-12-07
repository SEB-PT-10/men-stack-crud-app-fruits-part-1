<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Build a Landing Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to render a homepage with a navigation partial.

## Problem: Users need a place to start

We already know how to render an EJS file. Replace our temporary home route:

```js
app.get('/', (req, res) => {
  res.render('home.ejs');
});
```

Keep the `.ejs` extension in every `res.render()` call, as in `res.render('home.ejs')`. Express uses that extension to select the installed EJS package.

Use our familiar navbar partial. For now, the two fruit links will not work until we build those routes.

```html
<!-- views/partials/nav.ejs -->
<nav>
  <a href="/">Home</a>
  <a href="/fruits/new">Add a Fruit</a>
  <a href="/fruits">All Fruits</a>
</nav>
```

```html
<!-- views/home.ejs -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fruits</title>
</head>
<body>
  <%- include('partials/nav.ejs') %>
  <h1>Welcome to the Fruit Market!</h1>
  <p>Keep track of your fruits in one place.</p>
  <img class="hero" src="https://images.pexels.com/photos/2706845/pexels-photo-2706845.jpeg?auto=compress&dpr=1&h=750&w=1260" alt="Fresh fruits at a market">
</body>
</html>
```

[Homepage photo by Galvão Menacho on Pexels](https://www.pexels.com/photo/assorted-fruits-in-baskets-2706845/).

Save your files and visit `/`. You should see the homepage, photo and navigation links. The page is still unstyled. We will connect a stylesheet next.

🎓 **You Do:** Change the welcome text and refresh the browser. Confirm that Home returns to `/`. The fruit links will work after we build those routes.
