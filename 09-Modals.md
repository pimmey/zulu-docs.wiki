## Modals
This theme includes a lot of modals for secondary content, like project case study or blog post.

While occupying quite a lot of rows of code, the overall structure is rather simple. There are two parts of modal.

### Modal trigger
This will be an `<a>` element, which will act like a layout block. One thing you should notice though, is that it requires `modal-trigger` class and its `href` should point to the `id` of corresponding modal.

Let's take the first project as an example:
```html
<a href="#vase" class="modal-trigger">
  <img src="./assets/images/cases/vase.png" class="responsive-img">
</a>
```

### Modal window
The modal itself consists of several elements. First of all, it requires the `id`, which is being used in your trigger's `href`, as well as `modal` and `bottom-sheet` classes.

Besides that, the inner structure must include the following elements:
- A close button with particular classes – `modal-close` and `absolute`:
```html
<div class="modal-close absolute">&times;</div>
```
- Modal content, the part where you actually include everything else. It can be anything really. Use block layouts, include texts, quotes, images, videos, etc. Don't forget to include Materialize's grid divs, like `<div class="row">` and `<div class="col s12 m8 l6">` to ensure proper spacing and alignments.

## Carousel
You can include a carousel in your modals, with the following structure:
```html
<div class="slider">
    <ul class="slides">
        <li>
            <img src="./assets/images/blog/mountain.jpg" alt="Mountain">
        </li>
        ...
    </ul>
</div>
```