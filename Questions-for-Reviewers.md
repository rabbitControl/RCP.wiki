chained Parameters:
* chaining parameter would allow a synchronized update of parameters (which the optimized updateValue does not allow right now), something like a flush. -> what would be the usecase?
* does the packet need a timestamp / id? -> what would be the usecase?
* size-prefixed strings vs. zero-terminated strings: pro, con?
* zero-terminators vs option-stop-bit (MSB)
* int32 id vs. string id
* missing datatypes?
* missing options in datatypes?
* public API of server/client - what's missing?
* how do you want error handling: return bools, throw exceptions, have one global OnError event?
* why send the datatype with every message?

