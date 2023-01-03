### Clone the repo

you can clone the git repository using following command

```sh
git clone https://github.com/dilipchandima/Looks.git
```

### Install dependencies

The dependencies of this project is maintain using `yarn`
to install the dependencies you need to enter following commands from your working directory

Go to project directory

```sh
cd Looks
```

Install dependencies

```sh
yarn
```

Install `Pods`

```sh
npx pod-install ios
```

now you are ready to run the project ! :smiley:

### Run the project

To run the project you need to start the metro server and run the project on iOS, and because we are using iOS `ARKit` you need to connect a iphone and run this project using XCode

Start the metro server

```sh
yarn start
```

Open the `Looks.xcworkspace` file from `Looks/ios`

[[/images/Finder.png|Finder]]

Select the plugged in device from the list and run the project

[[/images/SelectDevice.png|Finder]]

Cheers :beers:
You can see the project is starting in your device
