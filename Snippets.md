## Selectors

Get OFString instance from selector:

`OFString* selectorName = @(sel_getName(@selector(foo));`

Get Selector from OFString instance:

`SEL selector = sel_registerName([@"foo" UTF8String]);`