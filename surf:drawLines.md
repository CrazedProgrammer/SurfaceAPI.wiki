`surf:drawLines(points, mode, char, backcolor, textcolor)`  
Draws a collection of lines with the specified character, background color and text color.  
The points are formatted like this: `{x1, y1, x2, y2, x3, y3, x4, y4...}`  
There are 3 different drawing modes:  
1. Draws all lines normally, from (x1, y1) to (x2, y2) and then a new line from (x3, y3) to (x4, y4) and so forth.  
2. Draws a string of lines. Every point adds a new line. From (x1, y1) to (x2, y2) to (x3, y3) to (x4, y4) and so forth.  
3. Draws a line from the first point to every other point. From (x1, y1) to (x2, y2) and then a new line from (x1, y1) to (x3, y3) and so forth.