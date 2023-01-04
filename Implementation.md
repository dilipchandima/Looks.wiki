## Folder Structure

This is the folder structure of the application, the root folder is `src` which contains all the source files.

```
src
├── components
│   └── LooksCamera
│       └── components
├── navigation
├── res
│   └── icons
├── screens
└── store
```

| Folder Name | Description                                                                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| components  | This folder contains all the components which need to implement the UI                                                                                            |
| navigation  | This contains the navigation components and logics, we can have the authorization logics that wchich screens need to show when login and to which user privileges |
| res         | All the theme related files, images, SVGs, will be placed here                                                                                                    |
| screens     | This contains the React Native app screens (in this case `Camera Screen` and `Result Screen`)                                                                     |
| store       | This contains the state of the application, the React Context related files (context, providers, hooks) or Redux related files (saga, reducers ...)               |

## Code quality standards

To maintain the code quality, `ESLint` and the `Pritter` is configured, this will help to maintain same code standards everywhere, and also when commit the new changes the lintings will be check using a `pre-commit` hook
