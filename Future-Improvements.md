## Git Commits

we can use [commitizen](https://www.npmjs.com/package/commitizen) and this will help to maintain better structure when commit the changes

## Design System

Here we are developing common components so, we can use the [Storybook](https://storybook.js.org/) to showcase our components, that will be very easy to document the component

we can create our own design system and publish a `npm` module as well

## Build Pipelines

For automate the development and distribution of the `Dev` and `Prod` application we can use [AppCenter](https://appcenter.ms/) platform to implement CD/CI pipeline. the integration with the Appcenter is very easy, we can have different environments by maintaining repo branches and the `dev` and `staging` release can be done directly through the Appcenter and also we can distribute to the AppStore and PlayStore by integrating then to the Appcenter, then the distribution will be few mouse clicks. we can setup builds by `manually` and also by triggering github branch triggers `commits` or `merging` events

## Logging

When we release the application we need to collect the error logs to fix some production issues, we can use [Sentry](https://sentry.io/) to track the logs according to user, platform, time ...

This will be very helpful in the debugging process when users complaining about issues we cannot ans for more details or screenshots about the issues, but with using this kind of logging tools we can track error logs, the steps user following, the platform he is using like that,

## Marketing

When we do the marketing, it is very helpful to have the user interactions with the app, to that we can use [Firebase](https://firebase.google.com/?gclsrc=ds&gclid=CP3NxvmdrfwCFWPi1AodL7IAVg&gclsrc=ds), we can use the free products of Firebase as Ex: Analytics to track the events, Push Notifications and In-App Messaging to send notifications and Dynamic Links to implement referrals platforms ( when click on a link we can redirect to the app or app store using Dynamic Links)
