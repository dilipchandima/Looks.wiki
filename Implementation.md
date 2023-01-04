## React native native components

In this project the camera component is developed using [React Native iOS Native UI Components](https://reactnative.dev/docs/native-components-ios).
The native code of the Camera view is developed using Swift (it is provided in the task) - [gist](https://gist.github.com/ArsenyYankovsky/212c62e2915b9ca6c0cc4822d5a3399a), to bridge the native camera view with React Native we need following implementation,

because we are using swift to implement the view we need to create a bridging header to objectiveC, and we need to implement Swift Manager class which look like this,

```swift
//LooksCameraManager.swift

import Foundation
import UIKit

@objc(LooksCameraManager)
class LooksCameraManager: RCTViewManager {

  private var looksCamera = LooksCamera()

  override func view() -> UIView {
    return looksCamera;
  }

  @objc func takePhoto(){
    looksCamera.takePhoto()
  }

  override static func requiresMainQueueSetup() -> Bool {
    return true
  }
}
```

We need to

## Components

## Code quality standards
