# Centurion Features
Every feature of this framework is tested using a machine that resembles a computer and was built by a man looking strangely like a developer, but not entirely the case. 

## Grid
The Centurion grid system is built using SCSS which makes it highly extensible and customizable for any web project. The default build of Centurion available in the repository uses a 12 grid layout, however, you can adapt the grid to use 16, 18, or a number that you use.

Developed along the same lines as the [960 grid built by Nathan Smith](http://960.gs) in its class usage and code structure. The basic setup available on [Github](http://github.com/jhough10/Centurion/) features a 12 grid (960 px) layout for desktops and using CSS3 media queries is responsive down to smartphones (360 px). 

### Basic Structure
Utilizing the grid requires a container wrapper followed by the grid sizes that you want to use. If using the default 'grid-12' your grids should equal 12, so a 'grid-4' and 'grid-8' equal 12.

'''html
    <div class="container">
        <div class="grid-4">
            …
        </div>
        <div class="grid-8">
            … 
        </div>
    </div>
'''