# Problems encountered when writing ImagePut

### Q: Why does the following regex `([a]{2})+` fail for long strings? 

A: I don't know. AutoHotkey hates the 1+ operation and will only permit it for short input strings. As a workaround, use the Kleene star (possessive) instead. `([a]{2})*+`. The counter bracket is irrelevant, `([a][a])+` would fail also. 


