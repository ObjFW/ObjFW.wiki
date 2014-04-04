### Selectors

Get OFString for selector:  
`OFString *selectorName = @(sel_getName(@selector(foo));`

Get selector for OFString:  
`SEL selector = sel_registerName([@"foo" UTF8String]);`