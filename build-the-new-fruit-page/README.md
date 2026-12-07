<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Build the New Fruit Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create an EJS form that sends a POST request.

## Problem: How can a user add a fruit?

There are two jobs: show the form, then receive its data. These are two different requests.

```bash
touch views/fruits/new.ejs
```

Add the **New** route:

```js
app.get('/fruits/new', (req, res) => {
  res.render('fruits/new.ejs');
});
```

Create the form. This should feel familiar from HTML Forms!

```html
<!-- views/fruits/new.ejs -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Add a Fruit</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <%- include('../partials/nav.ejs') %>
  <h1>Add a Fruit</h1>
  <form action="/fruits" method="POST">
    <label for="name">Fruit name:</label>
    <input type="text" id="name" name="name" required>

    <label for="image">Image URL:</label>
    <input type="url" id="image" name="image" required>

    <div>
      <input type="checkbox" id="is-ready" name="isReadyToEat">
      <label for="is-ready">Ready to eat?</label>
    </div>

    <button type="submit">Add Fruit</button>
  </form>
</body>
</html>
```

> 💡 The form is at `/fruits/new`, but its `action` is `/fruits`. One route shows the form; another route will receive the submission. `name` becomes the key in `req.body`. The `id` connects an input to its label.

## Make the form easy to use

Add to `public/style.css`:

```css
form {
  display: grid;
  gap: 12px;
  max-width: 420px;
}

input[type="text"], input[type="url"], button {
  font: inherit;
  padding: 10px;
  border: 1px solid #cad8c6;
  border-radius: 6px;
}

button {
  background: #28613d;
  color: white;
  cursor: pointer;
}
```

Visit `/fruits/new`. Try clicking a label and submitting without a name. Notice the browser's validation. Try submitting a valid form: `Cannot POST /fruits` is expected until we create the POST route. Use a real image URL from the [photo bank](../references/README.md#fruit-photo-bank).

🎓 **You Do:** Before the next section, predict the keys of the object we should receive on the server. Why would a product listing website also ask for an image URL?
