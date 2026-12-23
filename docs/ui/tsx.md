---
title: Using JSX/TSX
status: new
comments: true
tags:
    - JSX
    - UI
---

The extension uses [Preact](https://preactjs.com/) for rendering JSX/TSX. Preact is a more lightweight alternative to React, making it a better suit for a Chrome extension.

Preact has an API similar (and in most cases identical) to that of React.

Example:

```tsx
render(<div>
    <h1>Title</h1>
    <p>Paragraph</p>
</div>, container);
```

## For JavaScript

You can natively use JSX in `.js` files.

## For Typescript

You can't natively use TSX in `.ts` files. To do so, you will need to change the file extension from `.ts` to `.tsx`
