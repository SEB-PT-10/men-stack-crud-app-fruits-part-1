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
<hr>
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

<hr>
</details>

<br>

Submit two fruits without restarting the server. The terminal should show both objects in the array. The array is outside the route so we do not create a new empty array for every request.

## 🎓 You Do: Display Our Fruits

We can see our fruits in the terminal, but our users cannot!

Build a page that displays the fruit objects stored in our `fruits` array.

### Your challenge

- Create `views/fruits/index.ejs` with the usual HTML boilerplate.
- Add an **All Fruits** page title and heading.
- Include our navigation partial and link to `/style.css`.
- Create a **GET route for `/fruits`** that renders this page.
- Pass the `fruits` array to the view using a **locals object**.
- Loop through the array in EJS. Display each fruit’s name and image.

For our CSS to work, put all the fruit cards inside a `<div class="fruit-grid">`. Use an `<article class="fruit-card">` for each fruit.

Each card should contain:

- An image with the fruit’s image URL as its `src` and its name as the `alt` text.
- An `<h2>` displaying the fruit’s name.

**Check your work:** After saving your changes, use the form to add two fruits. Visit `/fruits` and confirm that both fruits appear with their names and images.

<details>
<summary><strong>💡 View solution</strong></summary>
<hr>
<p>In <code>server.js</code>, add the Index route:</p>

<pre><code class="language-javascript">app.get('/fruits', (req, res) =&gt; {
  res.render('fruits/index.ejs', { fruits: fruits })
})</code></pre>

<p>In the locals object, the left <code>fruits</code> is the variable name available in EJS. The right <code>fruits</code> is our array in <code>server.js</code>.</p>

<p>Create the view:</p>

<pre><code class="language-bash">touch views/fruits/index.ejs</code></pre>

<p>In <code>views/fruits/index.ejs</code>:</p>

<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
  &lt;title&gt;All Fruits&lt;/title&gt;
  &lt;link rel="stylesheet" href="/style.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;%- include('../partials/nav.ejs') %&gt;
  &lt;h1&gt;All Fruits&lt;/h1&gt;

  &lt;div class="fruit-grid"&gt;
    &lt;% fruits.forEach((fruit) =&gt; { %&gt;
      &lt;article class="fruit-card"&gt;
        &lt;img src="&lt;%= fruit.image %&gt;" alt="&lt;%= fruit.name %&gt;"&gt;
        &lt;h2&gt;&lt;%= fruit.name %&gt;&lt;/h2&gt;
      &lt;/article&gt;
    &lt;% }) %&gt;
  &lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><code>forEach()</code> repeats the card HTML for each fruit. We use <code>&lt;% %&gt;</code> to run the loop and <code>&lt;%= %&gt;</code> to insert each fruit’s values into the HTML.</p>
<hr>
</details>

<br>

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
