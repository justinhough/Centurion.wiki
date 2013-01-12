### Nesting Grids
The best part of any grid system is the ability to nest elements to make a grid smaller without having to make the code more complicated.

For example, say that you want to have content in a 'grid-6', but you also want to add three images with captions side-by-side beneath the main block of text.

```html
    <div class="grid-6">
        <p>Some text talking about something, which is followed by some awesome images below that sell the point.</p>
        <div class="grid-2 alpha">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
        <div class="grid-2">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
        <div class="grid-2 omega">
            <img src="" alt="" />
            <p>Image caption is written here</p>
        </div>
    </div>
```

**Alpha and Omega**
Each grid element has a margin of 10px on either side to give a nice 20px space between each grid, while this provides a nice aesthetic it causes issues when nesting elements causing the last grid element to wrap to a new line. In the code example above there are two classes utilized to fix this problem: ```alpha``` and ```omega```.

The ```alpha``` class removes the left margin on the first element that is nested in another grid. The ```omega``` class does the exact opposite, which removes the right margin from the last element. Notice that the middle ```grid-2``` does not have a second class, this is because it does not need it. Only the first and last elements require this fix for the grid to layout properly. *Note: Do not put use ```alpha``` or ```omega``` on outer grid elements, such as on the ```grid-6``` in the example above. Margins only need be removed on nested elements within another grid.*