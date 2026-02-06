---
name: writing-web
description: Simple web development with HTML, CSS, & JS. Use when writing or reviewing web templates, stylesheets, or scripts.
user-invocable: false
context: fork
agent: web-engineer
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
---

# Web Development (Simple, Modern)

## Philosophy

1. **HTML first** - Semantic markup does the work
2. **CSS second** - Styling and layout
3. **JS last** - Only when nothing else works

## Patterns

### Semantic HTML

```html
<header>
  <nav><a href="/">Home</a></nav>
</header>
<main>
  <h1>Title</h1>
  <article>Content</article>
</main>
<footer>&copy; 2024</footer>
```

**Use native elements:**

- `<button>` for actions
- `<a>` for navigation
- `<details>`/`<summary>` for accordions
- `<dialog>` for modals

### Simple CSS

```css
:root {
  --primary: #2563eb;
  --spacing: 1rem;
}

.container {
  display: grid;
  gap: var(--spacing);
}

@media (min-width: 768px) {
  .container {
    grid-template-columns: 1fr 1fr;
  }
}
```


### Minimal JS

```javascript
// Only when HTML/CSS can't do it
document.body.addEventListener("click", (e) => {
  if (e.target.matches("[data-copy]")) {
    navigator.clipboard.writeText(e.target.dataset.copy);
  }
});
```

## Avoid

- JS for things HTML can do (accordions, modals)
- CSS for things HTML can do (form validation)
- Deep selector nesting
- Wrapper div soup
