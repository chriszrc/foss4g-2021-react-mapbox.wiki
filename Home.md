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
1. Start adding in the example from react-map-gl, the first thing you'll find is that you can't auto import the dependencies, and that's because their example relies on default imports (which don't get names). This isn't typescript specific, just regular ES6. 
1. sdfdf
