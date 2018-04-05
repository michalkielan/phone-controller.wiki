### Naming
* Type names `UpperCamelCase`
* Variables underscore names `the_best_variable`
* Functions underscore names `void the_best_function()`
* Pointers start on the left `Type* type`
* Function specified only for uC should start with `hw_`

### Style
* Tabs are two characters, space only
* Comments: each function has doxygen comments style in the declaration.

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
* Nullptr checking should be if-checking in the user interface. Internal interface should be assertions 
   
