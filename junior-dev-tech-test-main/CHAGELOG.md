## Your change log

Bugs fixes - 
Added missing ; in App.vue line 23
Errors in product.json such as missing , and ""
product.json file in Product.vue had the wrong path, needed to be data/ and not assets/ 

Overview
Split page into two sections (Bootstrap grid);
Left: product images (4 images in a 2x2 grid)
Right- product details (title, colour, pricing, sizes, description)
Implemented discount calculation  
Displayed alternative colours 
added size selection buttons with dynamic active state  
Implemented “Add To Bag” button that alerts when adds a selected size  
Used Vue , Bootstrap, and SCSS for layout and styling

Issues to improve 
Colour alternatives don’t update main gallery yet, also have issues with displaying the navy and seal grey images
Maybe carousel for images
add to bag alert could be better 