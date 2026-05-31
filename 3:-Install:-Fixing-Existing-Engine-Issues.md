# Compilation Errors
Note: According to what I know the correct Solution would be to use the Correct Windows SDK and MSVC Versions for 5.2.1, But I havent figured out how to Configure it.

### error C4756: overflow in constant arithmetic
- This Error will appear in Random areas. It is caused by the compiler not liking INFINITY
- To fix it, replace INFINITY with this where needed:
```
std::numeric_limits<float>::infinity(); //for floats
std::numeric_limits<int>::infinity(); //for intergers
```

# Engine Crashes
### Illegal call to StaticFindObjectFast() while serializing object data or garbage collecting!
- This sometimes happens to me when Deleting an Actor from the Scene.
- Fix: TBD