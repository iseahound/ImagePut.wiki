## Problems encountered when writing ImagePut

### Q: Why does the following regex `([a])+` fail for long strings? 

A: I don't know. AutoHotkey hates the 1+ operation and will only permit it for short input strings. As a workaround, use the Kleene star (possessive) `([a]{2})*+`. instead. The counter bracket is irrelevant, `([a][a])+` would fail also. This workaround is used in the detection of hexadecimal and base64 strings.

### Q: What is the shortest possible image encoded into base64 and hex?

A: They are:

    ; 24 bytes. A black pixel. Unstable.
    ImagePutWindow("R0lGODlhAQABAAAAACwAAAAAAQABAAAC")
    ImagePutWindow("474946383961010001000000002c00000000010001000002")

    ; 33 bytes. Smallest possible 1x1 transparent pixel.
    ;ImagePutWindow({base64: "R0lGODlhAQABAAAAACH5BAEAAAAALAAAAAABAAEAAAIA"})
    ;ImagePutWindow({hex: "4749463839610100010000000021f90401000000002c0000000001000100000200"})

For a nice 32 base64 and 48 hex string length.

Source: https://stackoverflow.com/questions/2570633/smallest-filesize-for-transparent-single-pixel-image

### Q: What is the smallest image accepted by GDI+?

A: At least when using the `CloneImage` and `CreateBitmapFromScan0` functions, the smallest valid bitmap is 1x1 or else it returns 0 as the pointer. 

### Q: Can the mysterious stock bitmap ever be leaked?

A: No. Although it cannot be retrieved via `GetStockObject`, it can be retrieved by the following code:

    ; Get a pointer to the mysterious stock bitmap.
    ; See: https://devblogs.microsoft.com/oldnewthing/20100416-00/?p=14313
    MsgBox % obm := DllCall("CreateBitmap", "int", 0, "int", 0, "uint", 1, "uint", 1, "ptr", 0, "ptr")

