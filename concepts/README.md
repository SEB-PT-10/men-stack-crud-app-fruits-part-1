<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Concepts</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to describe the purpose of a CRUD application.

## What are we building?

Imagine you work at a small fruit shop in Manama. Staff want a simple website to track their fruits. They should be able to add a fruit, see the fruits they have, change information about a fruit, and remove a fruit.

These four operations are called **CRUD**:

| Operation | Our Fruits app | Other applications |
| --- | --- | --- |
| Create | Add a fruit | Book an appointment |
| Read | View fruits | View a list of products |
| Update | Change a fruit's details | Change a delivery address |
| Delete | Remove a fruit | Cancel a reservation |

A fruit will have three properties:

```js
{
  name: 'Mango',
  isReadyToEat: true,
  image: 'https://example.com/mango.jpg'
}
```

The `image` is a string: the address of a photo, not the photo itself. The example address above is only an illustration; we will provide real photo links later.

We will build this app one feature at a time. First, we will use JavaScript and forms we already know. Later, we will discover why we need a database.

🎓 **You Do:** Think of an online store or a clinic booking system. Give an example of each CRUD operation.
