<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Store Fruits in an Array</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to store submitted objects in memory and render an Index page.

## Problem: Receiving data does not mean we are saving it

We already know a way to store multiple objects in JavaScript: an array. Add this near the top of `server.js`, after the middleware and before the routes:

```js
const fruits = [];
```

```markdown
## 🎓 You Do: Store Our Fruits

We have created a `fruits` array. Update the existing POST route so that each form submission adds a fruit to this array.

Your route should:

- Keep the existing checkbox conversion.
- Add the submitted fruit data to `fruits`.
- Log the entire array in the terminal.
- Send `"Fruit added!"` back to the browser.

**Check your work:** Submit two different fruits without restarting the server. Your terminal should show an array containing both fruit objects.

<details>
<summary><strong>💡 View solution</strong></summary>

<pre><code class="language-javascript">app.post('/fruits', (req, res) =&gt; {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true
  } else {
    req.body.isReadyToEat = false
  }

  fruits.push(req.body)
  console.log(fruits)
  res.send('Fruit added!')
})</code></pre>

<p><code>fruits.push(req.body)</code> adds the submitted fruit object to the end of our array.</p>

</details>
```
Submit two fruits without restarting the server. The terminal should show both objects in the array. The array is outside the route so we do not create a new empty array for every request.

## Problem: We can see the fruits in the terminal, but our users cannot

We have an array of fruit objects that exists on `server.js` how can we list the array in our ejs file?  Remember our locals object *hint hint*

Add the **Index** route:

```js
app.get('/fruits', (req, res) => {
  res.render('fruits/index.ejs', { fruits: fruits });
});
```

The locals object key (left `fruits`) is the variable name the EJS view will receive. The value (right `fruits`) is our array in `server.js`. 

```bash
touch views/fruits/index.ejs
```

```html
<!-- views/fruits/index.ejs -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>All Fruits</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <%- include('../partials/nav.ejs') %>
  <h1>All Fruits</h1>
  <div class="fruit-grid">
    <% fruits.forEach((fruit) => { %>
      <article class="fruit-card">
        <img src="<%= fruit.image %>" alt="<%= fruit.name %>">
        <h2><%= fruit.name %></h2>
      </article>
    <% }); %>
  </div>
</body>
</html>
```

Add to `public/style.css`:

```css
.fruit-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
}

.fruit-card {
  background: white;
  padding: 12px;
  border-radius: 12px;
}

.fruit-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
}
```

Now change the last line of the Create route from `res.send('Fruit added!');` to:

```js
res.redirect('/fruits');
```

A redirect tells the browser to make a new request. Here, after the POST, the browser makes a GET request to `/fruits` and displays the updated list. Refreshing that page repeats the GET, not the POST.

🎓 **You Do:** Add an Apple and a Banana using the photo bank. Check that both appear in the list. Open the Index page in a second browser tab. Can both tabs see the fruits?

## The experiment

First, finish all code changes above and add two fruits so the list is not empty. In the running nodemon terminal, type `rs` and press Enter. Wait for the server to restart, then refresh `/fruits`.

> 💡 Saving a JavaScript file also makes nodemon restart the server and reset this array. During this experiment, add the fruits after your final code change.

Where did the fruits go? Why is the array empty again? Part 2 will solve this problem with persistent storage.
