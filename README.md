# Sass Styling Playground

Clean, structured, and professional SCSS examples for learning how Sass improves stylesheet organization.

---

## Project Overview

This project demonstrates core Sass features in a compact, beginner-friendly stylesheet. It uses variables, nesting, and mixins to keep styles reusable, readable, and easy to maintain.

---

## What This Project Shows

- Consistent design values with variables
- Structured selectors with nesting
- Reusable style blocks with mixins
- A simple workflow for compiling SCSS into CSS

---

## Featured SCSS Techniques

### Variables

Variables store repeated values in one place so your design stays consistent.

```scss
$primary-color: #007bff;
$font-size: 16px;
```

### Nesting

Nesting keeps related selectors grouped together and mirrors your HTML structure.

```scss
.header {
  h1 {
    font-size: 2em;
  }
}
```

### Mixins

Mixins package reusable declarations into a single block that can be included anywhere.

```scss
@mixin rounded-corners($radius) {
  border-radius: $radius;
}
```

---

## Example Output

The compiled CSS includes styles for a small layout featuring a header, about section, features list, and example block.

---

## File Structure

- [styles.scss](styles.scss) - Source Sass file
- [styles.css](styles.css) - Compiled CSS output

---

## How To Compile

Install Sass if needed:

```bash
npm install -g sass
```

Compile once:

```bash
sass styles.scss styles.css
```

Auto-compile while editing:

```bash
sass --watch styles.scss:styles.css
```

---

## Best Practices

- Keep nesting shallow to avoid overly specific selectors.
- Use variables for repeated values like colors, spacing, and font sizes.
- Use mixins for reusable groups of declarations.
- Check the compiled CSS when debugging Sass behavior.

---

## Summary

This project is a clean starting point for building maintainable Sass stylesheets. It shows how SCSS can reduce repetition while keeping your codebase organized and professional.

