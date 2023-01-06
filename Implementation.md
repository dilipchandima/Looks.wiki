## Folder Structure

This is the folder structure of the application, the root folder is `src` which contains all the source files.

```
├── src
│   ├── navigation
│   ├── res
│   │   └── icons
│   ├── store
│   ├── components
│   │   └── LooksCamera
│   │       └── components
│   └── screens
└── test
    ├── components
    └── screens

```

| Folder Name | Description                                                                                                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| components  | This folder contains all the components which need to implement the UI                                                                                                |
| navigation  | This contains the navigation components and logics, we can have the authorization logics (ex: which screens need to show when login and to check the user privileges) |
| res         | All the theme related files, colors, font constants, images, SVGs, will be placed here                                                                                |
| screens     | This contains the React Native app screens (in this case `Camera Screen` and `Result Screen`)                                                                         |
| store       | This contains the state of the application, the React Context related files (context, providers, hooks) or Redux related files (saga, reducers ...)                   |
| test        | This folder contains all the unit test and component testing and also this should maintain same folder structure as `src` folder                                      |

## Code quality standards

To maintain the code quality, `ESLint` and the `Pritter` is configured, this will help to maintain same code standards everywhere, and also when commit the new changes the linting will be check using a `pre-commit` hook before commit the changes, if there is a lint failed the commit will not be happen.
