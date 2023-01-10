**Only on AutoHotkey version 2**

## For loops

Basically you have several options depending on how many parameters you choose to pass.


Simple Example
```
pic := ImagePutBuffer("https://picsum.photos/2/3") ; 2 x 3 pixel image
pic.show(1)                                        ; or ImagePutWindow(pic)
for color in pic                                   ; Enumerate a single value
   MsgBox color                                    ; Get color
```
The above example 
Returns the x, y coordinate and the color.
```
for x, y, c in pic
   pic[x, y] := 0xFF0000 ; Sets the x, y to red.
```
Here you can get the red, green, and blue components.
```
for x, y, c, r, g, b in pic
   MsgBox x ", " y
   . "`n" c
   . "`n" r ", " g ", " b
```
Here you can get the red, green, blue, and alpha components.
```
for x, y, c, r, g, b, a in pic
   MsgBox x ", " y
   . "`n" c
   . "`n" r ", " g ", " b ", " a
```

If for some reason you just want the image as a 1-dimensional array 

```
for i, c in pic
   Msgbox i
```