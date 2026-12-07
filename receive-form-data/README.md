<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Receive Form Data</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to inspect POST form submissions and convert checkbox data.

## Problem: The browser sends a request, but we do not have a route to receive it

Add the **Create** route. For now, we will only look at the submitted data.

```js
app.post('/fruits', (req, res) => {
  console.log(req.body);
  res.send(req.body);
});
```

Visit `/fruits/new`. Submit a mango with the image URL from the [photo bank](../references/README.md#fruit-photo-bank) and check Ready to eat.

In the terminal and browser, you should see an object like this:

```js
{
  name: 'Mango',
  image: 'https://.../mango.jpeg',
  isReadyToEat: 'on'
}
```

Try again without checking the box. What is missing?

## Problem: We want a Boolean, but the form sends a string or nothing

An ordinary checkbox with no `value` attribute sends the string `'on'` when checked. An unchecked checkbox is not included in the submitted data at all. We can turn both cases into a Boolean using an `if/else` we already know.

Replace the Create route:

```js
app.post('/fruits', (req, res) => {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true;
  } else {
    req.body.isReadyToEat = false;
  }

  console.log(req.body);
  res.send(req.body);
});
```

The conversion is useful in other apps too: a product might be in stock, an appointment might be confirmed, or a task might be complete.

🎓 **You Do:** Submit two fruits, one checked and one unchecked. Confirm both responses now contain a Boolean. What happens if you remove `name="image"` from the input? Test it, then restore it.

Our server now receives useful data. But where are we keeping it?
