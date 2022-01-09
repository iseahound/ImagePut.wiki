## Problems encountered when writing ImagePut

### Q: Why does the following regex `([a])+` fail for long strings? 

A: I don't know. AutoHotkey hates the 1+ operation and will only permit it for short input strings. As a workaround, use the Kleene star (possessive) `([a]{2})*+`. instead. The counter bracket is irrelevant, `([a][a])+` would fail also. 


