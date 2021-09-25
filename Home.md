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

