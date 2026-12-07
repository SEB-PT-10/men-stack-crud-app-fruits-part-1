<h1>
  <span class="headline">Fruits - Part 1</span>
  <span class="subhead">Part 1 Checkpoint</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to verify form submissions, stylesheet loading and in-memory storage.

## Our routes so far

| Route | Method | URL | Job |
| --- | --- | --- | --- |
| Home | GET | `/` | Render the homepage |
| New | GET | `/fruits/new` | Display the form |
| Create | POST | `/fruits` | Add the submitted object to the array |
| Index | GET | `/fruits` | Display the fruits in the array |

The browser requests `/style.css` separately. Our static middleware serves `public/style.css`.

## 🎓 You Do: Check Part 1

1. Confirm that changing a CSS color and refreshing changes the page.
2. Add an Apple with Ready to eat checked.
3. Add a Banana with Ready to eat unchecked.
4. Check the terminal: the array should contain two objects with Boolean readiness values.
5. Confirm that both photos and names appear on the Index page.
6. Open `/fruits` in another browser tab. Both tabs should show the same list.
7. Type `rs` in the running nodemon terminal and press Enter. Refresh `/fruits` and observe the empty list.

Complete your JavaScript changes before adding the two fruits. Nodemon also restarts when those files change, which resets the array.

## Ready for Part 2

Keep this student application repository. Part 2 continues from these files and replaces the array with persistent storage. You do not need to build the forms or stylesheet again.
