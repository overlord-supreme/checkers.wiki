<link href="checkers.css" rel="stylesheet"></link>


### GIMP?


### SVG?
- [Example](https://freesvg.org/chess-board)
- [SVG in HTML](https://www.w3schools.com/graphics/svg_inhtml.asp)
- [Board](https://freesvg.org/checkers-board)
- [Pieces](https://commons.wikimedia.org/wiki/Category:SVG_chess_pieces)
- [Do I use <img>, <object>, or <embed> for SVG files?](https://stackoverflow.com/questions/4476526/do-i-use-img-object-or-embed-for-svg-files)
- [SVG for Everybody](https://github.com/jonathantneal/svg4everybody)
- [Inkscape Glow Tutorial](http://www.ionflux.org/en/inkscape_glow_tutorial_01.html)

### UNICODE
- (Think `CS-164`)
- [Chess + Using Tables](https://stackoverflow.com/questions/18505921/chess-using-tables#18505975)
- [Full Example](https://jsfiddle.net/M6pfq/)
- [Checkers Alt Codes](https://altcodeunicode.com/alt-codes-die-checkers-shogi-symbols/)
- [Make table cells square](https://stackoverflow.com/questions/22835430/make-table-cells-square#22835903)
- [multiple classes on single element html [closed]](https://stackoverflow.com/questions/17366432/multiple-classes-on-single-element-html)
- [How To Create a Glowing Text](https://www.w3schools.com/howto/howto_css_glowing_text.asp)
- [Maintain the aspect ratio of a div with CSS](https://stackoverflow.com/questions/1495407/maintain-the-aspect-ratio-of-a-div-with-css?noredirect=1&lq=1)
- [How to style a div to be a responsive square? [duplicate]](https://stackoverflow.com/questions/19068070/how-to-style-a-div-to-be-a-responsive-square)
- [Grid of responsive squares](https://stackoverflow.com/questions/20456694/grid-of-responsive-squares/20457076#20457076)
- [How do I select every other div class element using just CSS (no js)](https://stackoverflow.com/questions/14986810/how-do-i-select-every-other-div-class-element-using-just-css-no-js)
- [CSS box-shadow Property](https://www.w3schools.com/CSSref/css3_pr_box-shadow.asp)
- [Inner Shadows in CSS: Images, Text and Beyond](https://designshack.net/articles/css/inner-shadows-in-css-images-text-and-beyond/)
- [CSS Selector that applies to elements with two classes](https://stackoverflow.com/questions/3772290/css-selector-that-applies-to-elements-with-two-classes)
- [Can a CSS class inherit one or more other classes?](https://stackoverflow.com/questions/1065435/can-a-css-class-inherit-one-or-more-other-classes)
- [CSS Fonts](https://www.w3schools.com/Css/css_font.asp)
- [Font scaling based on width of container](https://stackoverflow.com/questions/16056591/font-scaling-based-on-width-of-container)
- [How to wrap text around a div?](https://stackoverflow.com/questions/13296762/how-to-wrap-text-around-a-div)
- [How to force 2 DIVs one after another to start on new lines?](https://www.sitepoint.com/community/t/how-to-force-2-divs-one-after-another-to-start-on-new-lines/25219)
- [Can I force a page break in HTML printing?](https://stackoverflow.com/questions/1664049/can-i-force-a-page-break-in-html-printing)
- [div background color in print page doesn't work](https://stackoverflow.com/questions/6553439/div-background-color-in-print-page-doesnt-work)

| Symbol | Color | Type | Unicode  |
|--------|-------|------|----------|
|   ⛀   | White | Man  | `&#9920` |
|   ⛁   | White | King | `&#9921` |
|   ⛂   | Black | Man  | `&#9922` |
|   ⛃   | Black | King | `&#9923` |


<table id="chess_board" cellpadding="0" cellspacing="0">
<tr>
    <td>8</td>
    <td id="A8"><a href="#" class="rook black">&#9820;</a></td>
    <td id="B8"><a href="#" class="night black">&#9822;</a></td>
    <td id="C8"><a href="#" class="bishop black">&#9821;</a></td>
    <td id="D8"><a href="#" class="king black">&#9819;</a></td>
    <td id="E8"><a href="#" class="queen black">&#9818;</a></td>
    <td id="F8"><a href="#" class="bishop black">&#9821;</a></td>
    <td id="G8"><a href="#" class="night black">&#9822;</a></td>
    <td id="H8"><a href="#" class="rook black">&#9820;</a></td>
</tr>
<tr>
    <td><a href="#">7</a></td>
    <td id="A7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="B7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="C7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="D7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="E7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="F7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="G7"><a href="#" class="pawn black">&#9823;</a></td>
    <td id="H7"><a href="#" class="pawn black">&#9823;</a></td>
</tr>
<tr>
    <td><a href="#">6</a></td>
    <td id="A6"></td>
    <td id="B6"></td>
    <td id="C6"></td>
    <td id="D6"></td>
    <td id="E6"></td>
    <td id="F6"></td>
    <td id="G6"></td>
    <td id="H6"></td>
</tr>
<tr>
    <td><a href="#">5</a></td>
    <td id="A5"></td>
    <td id="B5"></td>
    <td id="C5"></td>
    <td id="D5"></td>
    <td id="E5"></td>
    <td id="F5"></td>
    <td id="G5"></td>
    <td id="H5"></td>
</tr>
<tr>
    <td><a href="#">4</a></td>
    <td id="A4"></td>
    <td id="B4"></td>
    <td id="C4"></td>
    <td id="D4"></td>
    <td id="E4"></td>
    <td id="F4"></td>
    <td id="G4"></td>
    <td id="H4"></td>
</tr>
<tr>
    <td><a href="#">3</a></td>
    <td id="A3"></td>
    <td id="B3"></td>
    <td id="C3"></td>
    <td id="D3"></td>
    <td id="E3"></td>
    <td id="F3"></td>
    <td id="G3"></td>
    <td id="H3"></td>
</tr>
<tr>
    <td><a href="#">2</a></td>
    <td id="A2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="B2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="C2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="D2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="E2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="F2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="G2"><a href="#" class="pawn white">&#9817;</a></td>
    <td id="H2"><a href="#" class="pawn white">&#9817;</a></td>
</tr>
<tr>
    <td><a href="#">1</a></td>
    <td id="A1"><a href="#" class="rook white">&#9814;</a></td>
    <td id="B1"><a href="#" class="night white">&#9816;</a></td>
    <td id="C1"><a href="#" class="bishop white">&#9815;</a></td>
    <td id="D1"><a href="#" class="king white">&#9813;</a></td>
    <td id="E1"><a href="#" class="wife white">&#9812;</a></td>
    <td id="F1"><a href="#" class="bishop white">&#9815;</a></td>
    <td id="G1"><a href="#" class="night white">&#9816;</a></td>
    <td id="H1"><a href="#" class="rook white">&#9814;</a></td>
</tr>
<tr>
    <td></td>
    <td><a href="#">A</a></td>
    <td><a href="#">B</a></td>
    <td><a href="#">C</a></td>
    <td><a href="#">D</a></td>
    <td><a href="#">E</a></td>
    <td><a href="#">F</a></td>
    <td><a href="#">G</a></td>
    <td><a href="#">H</a></td>
</tr>




## Pandoc and Mermaid
- [Mermaid in Pandoc](https://github.com/raghur/mermaid-filter)



