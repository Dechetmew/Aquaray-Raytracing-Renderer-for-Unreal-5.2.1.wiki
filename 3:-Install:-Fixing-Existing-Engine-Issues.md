# Compilation Errors
Note: According to what I know the correct Solution would be to use the Correct Windows SDK and MSVC Versions for 5.2.1, But I havent figured out how to Configure it.

### error C4756: overflow in constant arithmetic
- This Error will appear in Random areas. It is caused by the compiler not liking INFINITY
- To fix it, replace INFINITY with std::numeric_limits<float>::infinity(); in the following files:
```
RenderGraphPrivate.cpp(200)
PeakPicker.cpp(17)
LiveLinkClient.cpp(1711)
PoseSearchLibrary.cpp(29)
NNEQAUnitTestOpUnary.cpp(209)
```

# Engine Crashes
### Illegal call to StaticFindObjectFast() while serializing object data or garbage collecting!
- This sometimes happens to me when Deleting an Actor from the Scene.
- Fix: TBD