# My SP Clipper

A Firefox extension that will clip web pages into [Super Productivity](https://super-productivity.com) as tasks. I’m building it to learn TypeScript and browser extensions.

This is an unofficial hobby project.

## Status

Early development. Right now it opens a popup with a button. The button does nothing yet.

## Planned features

- Clip the page title and URL as a task
- Include selected text in the task notes
- Right-click menu
- Edit the title before saving
- Choose a project and tags

## Files

| File            | What it does                                          |
| --------------- | ----------------------------------------------------- |
| `manifest.json` | Tells Firefox the extension’s name, version and popup |
| `popup.html`    | The window that opens from the toolbar button         |

## Run it in Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on**.
3. Choose `manifest.json` from this folder.
4. Click the puzzle-piece button in the toolbar, then **My SP Clipper**.

After changing a file, press **Reload** on the same page. Temporary add-ons are removed when Firefox restarts.

## Roadmap

### A: Basics

- [x] 1. Learn a little TypeScript

### B: First extension

- [x] 2. Hello popup
- [ ] 3. Make the button respond
- [ ] 4. Show the page title and URL
- [ ] 5. Learn debugging

### C: The clipper

- [ ] 6. Grab selected text
- [ ] 7. Turn on the Super Productivity local API
- [ ] 8. Send the first task
- [ ] 9. Add an options page for the token
- [ ] 10. Handle errors

### D: Make it nice

- [ ] 11. Right-click menu
- [ ] 12. Title editing, styling and icon
- [ ] 13. Projects and tags

### Z: Finish

- [ ] 14. Package and sign with Mozilla
- [ ] 15. Bonus: Chrome support or a keyboard shortcut

## Security

Sending tasks will need the Super Productivity access token. Never write it into the code or commit it to Git.
