The MR module hasn't been used much because nobody has any idea what it does. It's no intuitive.


### Make it a module

It should, again, we part of iNZight (not a separate window). A package (iNZightMR) and a GUI (iNZightModule-MR), downloaded as needed.

### User Experience

When launching the module, the user should be presented with a window that asks them "What variables do you want to look at?" and then ask them to name the object. Then in the main module, instead of a list of variables, objects, new object name, ... we just need a simple "Select object _______ or New" (something like that).

Once created, the basic plot should just appear. Then a window that represents the main iNZight window almost exactly:
```
+----------------------------------+
| Select Object: ______________    |  <- a drop down menu
|                or create new     |
|                                  |
|                                  |
| Group by: _________________  X   |
|                                  |  <- add slider if selected
| Group by: _________________  X   |
|                                  |  <- add slider if selected
|                                  |
| Summary Button  |   Combinations |  <- I can't remember the other function...
+----------------------------------+
```

We can probably fit text info in there to very briefly describe the module and what the user will see.