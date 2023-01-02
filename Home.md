# React Native Developer Tech Task

## Description

Write a small camera app consisting of two screens.

Design in Figma available here: [https://www.figma.com/file/4QVLivBLBRicBcIhH0nPbk/Untitled?node-id=0%3A1&t=1nFcvLvYWWKu9Y1y-1](https://www.figma.com/file/4QVLivBLBRicBcIhH0nPbk/Untitled?node-id=0%3A1&t=1nFcvLvYWWKu9Y1y-1)

The app consists of two screens: **Camera Screen** and **Result Screen**.

The **Camera Screen** consists of a camera view and a single “photo” button. When the photo button is pressed, a user is taken to the **Result Screen** with the photo taken.

Please utilize a native camera view class available here: [https://gist.github.com/ArsenyYankovsky/212c62e2915b9ca6c0cc4822d5a3399a](https://gist.github.com/ArsenyYankovsky/212c62e2915b9ca6c0cc4822d5a3399a) for the camera view.

To take a photo with it, call its `takePhoto` method. The URL to a resulting photo will be returned as an `onResultImageExported` event.

```json
{
  "resultUrl": "/var/mobile/Containers/Data/Application/F5B44F92-FCA4-40D4-807E-01901F97E61E/Documents/photoProcessed.png",
  "target": 3
}
```

The Result Screen shows the photo taken by a user and allows a user to retake a photo by going back either by swiping or tapping “Retake” button. “Use photo” button does nothing.

## Guide

- [Implementation](wiki/Implementation)
- [LooksCamera Component](wiki/LooksCamera-Component)
- [Future Improvements](wiki/Future-Improvements)
