## Native implementation and Bridging with JS

In this project the camera component is developed using [React Native iOS Native UI Components](https://reactnative.dev/docs/native-components-ios).
The native code of the Camera view is developed using Swift (it is provided in the task) - [gist](https://gist.github.com/ArsenyYankovsky/212c62e2915b9ca6c0cc4822d5a3399a), to bridge the native camera view with React Native we need following implementation,

because we are using swift to implement the view we need to create a bridging header to objectiveC, and we need to implement Swift Manager class which look like this,

```swift
//  LooksCameraManager.swift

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

To bridge with React Native we need to create a objectiveC class with macros

```c
//  LooksCameraManager.m

#import <React/RCTBridgeModule.h>
#import <React/RCTViewManager.h>

@interface RCT_EXTERN_MODULE(LooksCameraManager, RCTViewManager)

RCT_EXTERN_METHOD(takePhoto)
RCT_EXPORT_VIEW_PROPERTY(onResultImageExported, RCTBubblingEventBlock)

@end
```

## JS component

Since we are developing native component the implementation will be different between iOS and Android, we to differ that we can use `ios.tsx` and `android.tsx` extensions to the file names, then React Native will pick the correct component according to the platform. here for the task we are only developing iOS component for the android the component will be empty.

This is the iOS implementation

```js
const LooksCameraNativeComponent = requireNativeComponent("LooksCamera");
const { LooksCameraManager } = NativeModules;

export type LooksCameraProps = {
  /**
   * Callback that is called when the user capture a image.
   */
  onCapture: (url: string) => void,
  /**
   * Outer container styles
   */
  containerStyle: ViewStyle,
  /**
   * Camera view styles
   */
  cameraViewStyle: ViewStyle,
};

const LooksCamera = ({
  onCapture,
  containerStyle,
  cameraViewStyle,
}: LooksCameraProps) => {
  const onTake = (e: any) => {
    onCapture(e.nativeEvent.resultUrl);
  };

  const captureImage = () => {
    LooksCameraManager.takePhoto();
  };

  return (
    <View style={containerStyle}>
      <LooksCameraNativeComponent
        style={cameraViewStyle}
        onResultImageExported={onTake}
      />
      <View style={styles.buttonContainer}>
        <ShutterButton onPress={captureImage} />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  buttonContainer: {
    justifyContent: "center",
    alignItems: "center",
    flex: 1,
  },
});

export default LooksCamera;
```
