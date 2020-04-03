Step 1: remove the `build folder`

![image](https://user-images.githubusercontent.com/19247680/78330328-f5b08600-75ad-11ea-928e-5f73713229cd.png)

Step 2: call `flutter clean`

Step 3: Go to the ios folder in the project, open the file `Runner.xcworkspace` with xcode.

Step 4: Select Runner -> Build Phase -> Thin Binary

![image](https://user-images.githubusercontent.com/19247680/78330238-b5e99e80-75ad-11ea-9bea-33dac1ea309c.png)

Step 5: Modify Thin Binary to:

```
/bin/sh "$FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh" embed
/bin/sh "$FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh" thin
```

![image](https://user-images.githubusercontent.com/19247680/78330210-a702ec00-75ad-11ea-9e32-3f7542f0b8ef.png)

Step 6: Run Build in Xcode 


## Ticket:
https://github.com/inspireui/support/issues/2503
