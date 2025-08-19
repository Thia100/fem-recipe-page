
## Table of contents


- [Table of contents](#table-of-contents)
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

### Screenshot

![](../fem-recipe-page.png)

### Links

- Solution URL: [Solution URL](https://github.com/Thia100/fem-recipe-page.git)
- Live Site URL: [Live Site URL](https://thia100.github.io/fem-recipe-page/recipe-page-main/index.html)

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

Changing bulllet points using;

```css
.preparation li::before{
  content: "•";
  color: var(--preptime-heading-color);
  margin-right: 10px;
}
```

Changing bullet point color;
```css
.instructions ol li::marker{
  color: var(--sections-heading-color);
  font-weight: var(--sub-h-fw-700);
}
```

## Author

- Frontend Mentor - [@Thia100](https://www.frontendmentor.io/profile/Thia100)
- Twitter - [@thia_wip](https://x.com/thia_wip)


