Originally Centurion was built only a responsive grid, so at its core Centurion is built to be responsive. Developed along the same lines as the [960 Grid](http://960.gs) built by Nathan Smith. The grid is built using a Sass mixin, which makes it highly customizable. The only portion of the grid system that uses a pixel width is the container. For desktops the default container is set to `1100px` wide and is fully fluid below `768px` for tablets and smartphones.

### Basic Structure

Utilizing the grid requires a container wrapper followed by the grid size that you want to use. For example, if you want to use the full width, then set `grid-100`. If you want to divide up your page based into two columns then you can do this: `grid-40` and `grid-60`. The number correlates to the percentage of the container that you want your content to occupy.

```
    <div class="container">
        <div class="grid-40">
            …
        </div>
        <div class="grid-60">
            … 
        </div>
    </div>
```

**Note:** For each row make sure that you elements add up to 100 across in order to utilize the full row. However, if you want to center one grid element on each row then you will want to use Centering Grids below.

### Nesting Grids

The best part of any grid system is the ability to nest elements within a single grid element to break down the space into smaller, manageable spaces.

For example, say that you want to have content in a `grid-60`, but you also want to add three images with captions side-by-side beneath the main block of text. In order to create this layout will need to put three `grid-33` grid elements inside the parent grid element.

```
    <div class="grid-60">
        <p>Some text talking about something.</p>
        <div class="grid-33 alpha">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
        <div class="grid-33">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
        <div class="grid-33 omega">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
    </div>
```
   
For a mobile layout, you can add `mobile-grid-50` to leave the main content divided in two when it reaches a mobile phone screen size. So if you had 

```
    <div class="grid-80">
        <p>Some text talking about something.</p>
        <div class="grid-25 mobile-grid-50 alpha">
            <img src="" alt="" />
        </div>
        <div class="grid-25 mobile-grid-50">
            <img src="" alt="" />
        </div>
        <div class="grid-25 mobile-grid-50">
            <img src="" alt="" />
        </div>
        <div class="grid-25 mobile-grid-50 omega">
            <img src="" alt="" />
        </div>
    </div>
```

Alpha and Omega Each grid element has a margin of 15px on either side to give a nice 30px space between each grid, while this provides a nice aesthetic it causes issues when nesting elements causing the last grid element to wrap to a new line. To fix the issue with this extra margin causing the last nested grid element to wrap there are two classes added into the grid core `alpha` and `omega`.

### Alpha and Omega

The alpha class removes the left margin on the first element that is nested in another grid. The omega class does the exact opposite, which removes the right margin from the last element. Notice that the middle `grid-25` does not have a second class. Only the first and last elements require this fix for the grid to layout properly. 

**Note:** Do not put use alpha or omega on outer grid elements, such as on the grid-6 in the example above. Margins only need be removed on nested elements when they are within another grid.

### Centering Grids

Centering grid elements is as easy as adding `center-grid` to your grid element. This will evenly space your element in the center of your grid container. 

```
    <div class="grid-60 center-grid">
        <p>Centered Grid</p>
    </div>
    <div class="clear"></div>
```

### Semantic Grid

If you're not font of column based grid systems then you can use Centurion Sass to build a custom semantic grid framework. You only have to specify what html element will be your grid container and what `aside` and `article` will receive in terms of width (size).

**Example**
```
    <section>
        <aside id="left-bar">
            ...
        </aside>
        <article id="content">
            ...
        </article>
    </section>
```