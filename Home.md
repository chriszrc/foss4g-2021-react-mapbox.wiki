Welcome to the foss4g-2021-react-mapbox wiki!

## Setup
1. Git clone the blank repo
1. Setup create react app blank project - add link
    ```
    cd foss4g-2021-react-mapbox
    npx create-react-app . --template typescript
    ```
1. Add the dependency for react-map-gl - add link
    ```
    npm install --save react-map-gl
    ```
1. Start by create a map component. Autogenerate the component with this https://github.com/arminbro/generate-react-cli:
    ```
    npx generate-react-cli component Map
    ```
    We're using typescript, react testing library, stories, stylesheets with sass, etc. 
1. 
    Start adding in the example from react-map-gl, the first thing you'll find is that you can't auto import the dependencies, and that's because their example relies on default imports (which don't get names). This isn't typescript specific, just regular ES6. So the react tag actually uses whatever name we assign that default import. I prefer to import the actual components, so we can look at node_modules (or the documentation) that this default export is actually the main InteractiveMap. The example also isn't in typescript, but contrary to what people might expect, we are doing typescript already, and you will already see one error, and that's that we are passing a function as a prop to our component, and react can't infer the type, so we have to explicitly declare it. 

    This
1. Then we want to be using the open source fork of mapbox, so install:
    `npm i maplibre-gl`
    Follow the instructions here
1. Except that the very next step is add a one liner to your webpack config. Unfortunately, unless you want to add craco (which is totally fine), there's no way to configure apps created by created-react-app without "ejecting". Ejecting just lifts the covers from your eyes, and all the complexity of properly building, bundling, testing, etc is revealed. [HERE SHOW PICTURE OF JS ENGINEERS CONFIGURING WEBPACK]. Ejecting isn't so bad though, especially for a smaller project that you might not ever really need to upgrade to all the latest and greatest features and depenendencies automatically. Plus, we will building most of this app not using create-react-app, so the code within this project will be minimal. 

1. With the basics working, it's time to move our project to codesandbox.io, along with stackblitz and a few others, these online IDEs are really useful and learning to use them is a good idea, because if you ever run into problems with your app, your chances are a 1000x better that someone will actually help or diagnose the problem for you on stackoverflow or even in github (if it's really a bug in the js libraries). They remove the issue of "it only does/doesn't work on my machine".

1. You said Typescript though, why. I recommend programming in Typescript because it's like having a friend help you code, it's like not coding in the dark. Typescript catches your errors as you're making them, rather than once you've actually run your program, and given that in large application, plenty of the app doesn't all run at startup, it also finds the errors that you won't encounter until you visit that particular section of your application. It also gives you a lot of visibility into what is actually happening when you're passing in or returning values, and easily links you to documentation. I'll show examples of all of these as we go through the creation of our app today. Lastly, I'd say that Typescript attempts to only demand the smallest modicum of additional code, and does as much as possible to not have you spending time on types. It will however, force you to actually understand the basics of the language, because the errors will be incomprehensible if you don't understand arrays, objects, etc. 
