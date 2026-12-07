<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Concepts</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to describe the purpose of a CRUD application.

## What are we building?

Imagine you work at a small fruit shop. Staff want a simple website to track their fruits. They should be able to add a fruit, see the fruits they have, change information about a fruit, and remove a fruit.

These four operations are called **CRUD**:

| Operation | Our Fruits app |
| --- | --- |
| Create | Add a fruit |
| Read | View fruits |
| Update | Change a fruit's details |
| Delete | Remove a fruit | 

CRUD operations are behind most major features of websites, such as booking appointments, viewing lists of products, changing payment methods or delivery addresses, canceling a reservation, etc.

A fruit will have three properties - the object below is a preview of code we will use later in our application when we begin to use a database to persist data.

```js
{
  name: 'Mango',
  isReadyToEat: true,
  image: 'https://example.com/mango.jpg'
}
```

The `image` is a string: the address of a photo, not the photo itself.

We will build this app one feature at a time. First, we will use JavaScript and forms we already know. Later, we will discover why we need a database.