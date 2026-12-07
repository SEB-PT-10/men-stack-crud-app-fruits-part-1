# Instructor Guide - Part 1

## Starting point and pacing

JavaScript arrays and objects, Intro to Express, EJS (including partials and forEach), HTML Forms, and nodemon. No database experience is needed.

Introduce the stylesheet as a new implementation: create public/style.css, serve it with express.static(), add the link and verify the result. The earlier forms lesson may contain a stylesheet, but students have not connected one themselves. Keep the navbar as a review of partials. Allow practice with checked and unchecked submissions before adding the array. Complete all JavaScript edits before adding the test fruits, because nodemon restarts clear the array. Finish by typing rs and observing the data disappear. Database installation and terminology belong to Part 2.

The config contains about 89 minutes of content and practice. Treat this as an estimate and allow extra time for troubleshooting and breaks.

## Consistent teaching choices

Use `nodemon server.js`, matching Intro to Express. Nodemon should already be installed. JavaScript changes trigger a server restart; EJS and CSS changes usually only need a browser refresh. Use `rs` in the running nodemon terminal for deliberate restart checks.

Keep `.ejs` in every `res.render()` call. Express selects EJS from that extension, so the lesson does not configure a default view engine.

Use one student app across all three parts. Keep code explicit, retain the navbar partial students already know, and add CSS gradually. Fruit photos remain URL strings. Test the photo links before class; the photo bank includes a download fallback.

## Repository notes

This folder is the complete curriculum source for `men-stack-crud-app-fruits-part-1`. Its README, both course landing pages and both course entries in `internal-resources/data/config.json` contain this part's lesson sequence only. The metadata structure and curriculum maintenance files are retained from the supplied lesson.

The included page layout uses the existing General Assembly curriculum assets. Preserve the usual curriculum hosting setup when publishing these repos. The Markdown files can also be read directly.
