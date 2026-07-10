# Taskflow

A clean, fast, single-file task manager that runs entirely in your browser. No build step, no backend, no dependencies to install.

Link: https://sejalpatil28.github.io/taskflow/

## Features

- Add, edit, complete, and delete tasks with inline editing
- Priority levels: High, Medium, Low
- Due dates with relative labels such as Today, Tomorrow, Overdue
- Instant search across all tasks
- Filters for All, Active, and Completed
- Drag and drop reordering
- Progress ring showing completion percentage
- Dark and light theme toggle, saved across sessions
- Local persistence using localStorage, no account or server needed
- Keyboard shortcuts: press / to jump to search, Esc to clear it
- Fully responsive, single file, zero build tooling

## Getting Started

Taskflow is a single static HTML file, so there is nothing to install or build.

Clone the repo and open the file:

```
git clone https://github.com/sejalpatil28/taskflow.git
cd taskflow
open index.html
```

Or just open the hosted version directly at https://sejalpatil28.github.io/taskflow/

## Tech Stack

- HTML5 and CSS3, with CSS custom properties for theming
- Vanilla JavaScript, no libraries or bundler
- Google Fonts: Plus Jakarta Sans and JetBrains Mono
- localStorage for client side data persistence

## Project Structure

```
taskflow/
  index.html   everything: markup, styles, and logic in one file
```

## Roadmap Ideas

- Export and import tasks as JSON
- Multiple lists or projects
- Optional cloud sync
- PWA support for offline install

## Contributing

Contributions are welcome. Feel free to open an issue or submit a pull request.

1. Fork the repo
2. Create a branch: git checkout -b feature/your-feature
3. Commit your changes
4. Open a pull request

## License

This project is licensed under the MIT License. Feel free to use, modify, and share it.

Built by Sejal Patil, https://github.com/sejalpatil28
