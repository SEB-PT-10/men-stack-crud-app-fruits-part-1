<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Build a Landing Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to render a homepage with a navigation partial.

## Users need a place to start

Let's build a homepage and navbar partial to use throughout our application:

```bash
mkdir views
mkdir views/fruits views/partials
```

```bash
touch views/home.ejs views/partials/nav.ejs
```

Let's add our HTML to our ejs files:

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

We already know how to render an EJS file. Replace our temporary home route:

```js
app.get('/', (req, res) => {
  res.render('home.ejs')
})
```

[Homepage photo by AXP Photography](https://www.pexels.com/photo/large-selection-of-fruit-at-the-market-stall-19227990/).

Save your files and visit `/`. You should see the homepage, photo and navigation links. The page is still unstyled. We will connect a stylesheet next.