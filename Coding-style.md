### Naming
* Type names `struct UpperCamelCase`C
* Variables underscore names `the_best_variable`
* Functions underscore names `void the_best_function()`
* Pointers start on the left `Type* type`
* Function specified only for uC should start with `hw_`

### Style
* Tabs policy: Tabs are two characters, space only
* Comments: Each function has doxygen comments style in the declaration.

### Indentation: 
* Each bracket in new line, every if/else/switch etc. should has own bracket even 
```C
if(1)
{
  return 1;
}
```

### Error handling
* Functions returns function should 0 or positive value with data, negative error code when error    
