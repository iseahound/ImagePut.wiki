Chances are, your pointer is **not**:

* an `IStream`
* an `IRandomAccessStream`
* or a `pBitmap`

but rather some pointer `ptr` and its `size`.

#### Pointer to Pixel Data

Given a pointer to pixel data, create a 2-D shape by adding `width` **or** `height`. All pixels are assumed to be 32-bit ARGB by default in the format of `0xAARRGGBB`.

    ; Only width or height is needed to infer a 2-D shape.
    shape := {ptr: ptr, size: size, width: 300}
    shape := {ptr: ptr, size: size, height: 200}
    buf := ImagePutBuffer(shape)

Full definition:

    ; Shapes the buffer into an 300x200 image. The user defines ptr and size.
    shape := {ptr: ptr, size: size, width: 300, height: 200, stride:300*4}
    buf := ImagePutBuffer(shape)

Internally, `ImagePut.BufferToBitmap(shape)` is called and creates a `pBitmap` from the given width, height, and stride. `pBitmap := ImagePutBitmap(shape)` is a special function where **the user owns the pointer**. Therefore, to create a `pBitmap` that isn't backed by user owned memory you must make a copy with `ImagePutBuffer` which manages the memory for you:

    ; Example showing how the pBitmap created via ImagePutBitmap is backed by user owned memory.
    test := ImagePutBuffer("https://picsum.photos/1000")
    shape := {ptr: test.ptr, size: test.size, width: test.width, height: test.height}
    pBitmap := ImagePutBitmap(shape) ; Backed by user owned memory
    buf := ImagePutBuffer(shape)     ; Copies data into ImagePut managed memory
    test := ""                       ; Frees the backing pointer

    ImagePutWindow(buf.pBitmap, "The clone has its memory managed by ImagePut")
    MsgBox "Danger! Use after free. Will throw as the backing memory is freed."
    ImagePutWindow(pBitmap, "should not be shown")
    

So, when in doubt make sure to use ImagePutBuffer() as it will always copy the memory into itself.

Because ImagePut is smart, it's possible to make do with less information. For example, the stride can be omitted, leaving just the width and height.

Choose one of the of following representations:

1. ptr, size, width, height, stride
2. ptr, width, height
3. ptr, stride, height
4. ptr, size, width
5. ptr, size, height
6. ptr, size, stride

Note that any missing parameters such as (size) can be calculated from the other existing values.

    buf := ImagePutBuffer("https://picsum.photos/800")
    ptr := buf.ptr
    size := buf.size

    ImagePutWindow({ptr: ptr, size: size, width: 800, height: 800, stride:800*4}, 1)
    ImagePutWindow({ptr: ptr, width: 800, height: 800}, 2)
    ImagePutWindow({ptr: ptr, height: 800, stride:800*4}, 3)
    ImagePutWindow({ptr: ptr, size: size, width: 800}, 4)
    ImagePutWindow({ptr: ptr, size: size, height: 800}, 5)
    ImagePutWindow({ptr: ptr, size: size, stride:800*4}, 6)

In other words, a buffer object is a valid image if it contains the `ptr` and `size` properties and at least one of the following: `stride`, `width`, or `height`. This simplifies conversion of a buffer's contents to an image.