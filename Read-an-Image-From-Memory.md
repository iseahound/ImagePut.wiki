Chances are, if you are reading this page, you have a pointer to memory and would like to convert it to an image.

So that means your pointer is very likely not going to be a:

* IStream
* IRandomAccessStream
* pBitmap

but rather some pointer `p` and its `size`.

### Pointer to Pixel Data

Your pointer must consist of an array of 32-bit integers, which means they are aligned along a 4-byte boundary.

Choose one of the of following representations:

1. ptr, size, width, height, stride
2. ptr, (size), width, height
3. ptr, (size), stride, height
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
