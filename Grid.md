The Centurion grid system is built using SCSS which makes it highly extensible and customizable for any web project. The default build of Centurion available in the repository uses a 12 grid layout, however, you can adapt the grid to use 16, 18, or a number that you use.

## How to Use the Grid
Utilizing the grid requires a container wrapper followed by the grid sizes that you want to use. If using the default 'grid-12' your grids should equal 12, so a 'grid-4' and 'grid-8' equal 12.

    <div class="container">
        <div class="grid-4">
        </div>
        <div class="grid-8">
        </div>
    </div>