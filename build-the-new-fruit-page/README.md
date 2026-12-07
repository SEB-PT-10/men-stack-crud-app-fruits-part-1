<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Build the New Fruit Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create an EJS form that sends a POST request.
## 🎓 You Do: Let a User Add a Fruit

**Learning objective:** Build a form, display it using an Express route, and receive the submitted data.

We need to complete two jobs:

1. Show the user a form.
2. Receive the information they submit.

Use your HTML Forms lesson for support. Work through each step and check your progress before continuing.

### 1. Organize our fruit pages

Until now, we have placed our pages directly inside `views`.

As our app grows, we will have several pages related to fruits: a form for adding a fruit, a list of fruits, and a page showing one fruit.

We will keep these pages together in a folder named `fruits`, inside `views`.

From your project’s root folder, run:

```bash
mkdir -p views/fruits
touch views/fruits/new.ejs
```

> 💡 `mkdir -p` also works if the folder already exists.

Our new page is located at `views/fruits/new.ejs`. Keep `home.ejs` and the `partials` folder where they are.

### 2. Prepare the page

In `views/fruits/new.ejs`:

- Add the usual HTML boilerplate.
- Set the page title to **Add a Fruit**.
- Add an `<h1>` containing **Add a Fruit**.
- Link to our stylesheet:

```html
<link rel="stylesheet" href="/style.css">
```

Include the navigation partial inside the `<body>`, before your heading:

```ejs
<%- include('../partials/nav.ejs') %>
```

> 💡 This page is inside `views/fruits`. The `../` means “go up one folder” to `views`, then look inside `partials` for `nav.ejs`.

### 3. Display the page

In `server.js`, write a **GET route** for `/fruits/new`.

Inside its callback, render the new page.

**Hint:** Express already looks inside `views`. Include the folder name when choosing the file:

```js
res.render('fruits/new.ejs')
```

You still need to write the route around this line!

> 💡 Creating a folder inside `views` organizes our files. We still need to write a route to display the page.

**Check your progress:** With the server running using `nodemon server.js`, visit `http://localhost:3000/fruits/new`.

You should see your heading and navigation.

### 4. Build the form

Below the heading, create a form that sends a **POST request to `/fruits`**.

Use the correct `action` and `method` attributes.

Add these inputs:

| Label text | Input `type` | Input `id` | Input `name` | Required? |
| ---------- | ------------ | ---------- | ------------ | --------- |
| Fruit name: | `text` | `name` | `name` | Yes |
| Image URL: | `url` | `image` | `image` | Yes |
| Ready to eat? | `checkbox` | `is-ready` | `isReadyToEat` | No |

Finish with a submit button containing **Add Fruit**.

#### A reminder about labels

Here is the first field to get you started:

```html
<label for="name">Fruit name:</label>
<input type="text" id="name" name="name" required>
```

Repeat this pattern for the other fields.

- `for` connects the label to an input with a matching `id`.
- `name` determines the property name we receive in `req.body`.

For the checkbox, place the input first and its label second. Put both inside one `<div>` so they stay together when we style the form.

> 💡 Leave the checkbox’s `value` attribute out for now. We will investigate the data it sends next.

### 5. Style the form

Our CSS can select these elements directly. You do not need to add any classes.

Add these rules to `public/style.css` if they are not already there:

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

**Check your progress:**

- Refresh the page and confirm the styling appears.
- Click the **Fruit name** label. The input should receive focus.
- Click **Ready to eat?**. The checkbox should toggle.
- Try submitting without a fruit name. The browser should ask you to complete it.

### 6. Receive the submitted data

Now write another route in `server.js`.

This route should:

1. Handle a **POST request to `/fruits`**.
2. Log the submitted data in the terminal.
3. Send the submitted data back to the browser.

Use your HTML Forms lesson to build it yourself.

**Hints:**

- Use `app.post()` to handle a POST request.
- The submitted information is in `req.body`.
- Use `console.log()` to inspect it in the terminal.
- Use `res.send()` to send a response.

Check that this middleware is already above your routes. Add it only if it is missing:

```js
app.use(express.urlencoded({ extended: false }))
```

### 7. Test the complete journey

Visit `/fruits/new` and submit:

- A fruit name.
- An image URL from our fruit photo bank.
- A checked **Ready to eat?** checkbox.

Confirm that the submitted data appears in both the terminal and browser.

Return to `/fruits/new` and submit another fruit with the checkbox unchecked. Compare the two results. We will explain the checkbox’s behavior next.

> ✅ We can now display a form and receive its data. We have not saved the fruit yet.