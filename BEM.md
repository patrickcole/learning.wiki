# BEM

> Block, Element and Modifier

```css
// Blocks are named as standard CSS classes
.block { 
}
// Elements declared with 2 underscores, after block
.block__element {
}
// Modifiers declared with 2 dashes, after block or after element
.block--modifier {
}
// element and modifier together
.block__element--modifier {
}
```

## Block

- Main interface element, such as a header, navigation, list, articles, etc.

```html
<header class="site-header"></header>
```

## Element

- Secondary interface elements or sub-interface elements. Things like a logo inside a header or profile picture inside of an article or author block.

```html
<img class="site-header__logo" alt="site logo">
```

## Modifier

- Ability to have themeable styles/classes
- Useful for primary, secondary, tertiary identification

```html
<h1 class="story__title--primary">Main Story Title</h1>
```

## SASS Shortcuts

```scss
.block-name {
  
  /* rules */
  
  &__element {
    /* rules */
  }
  &__another-element {
    /* rules */
  }
}
```

## Sources

- [Understanding CSS BEM](https://codeburst.io/understanding-css-bem-naming-convention-a8cca116d252)
