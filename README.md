# QuickNote

A small notes app built with React 18 and Bootstrap 5. You can add a note with a title and text, edit it in place, and delete it. The original description of the project: "QuickNote enables users to create, edit, and manage notes seamlessly, offering a straightforward platform for organizing thoughts, tasks, and ideas."

Notes are kept in React state in `src/Components/Home.js`, so they are lost when the page is refreshed. There is no backend or local storage. It was an early React exercise, and persisting the notes would be the obvious next step.

## Run it

```
npm install
npm start
```

Opens on http://localhost:3000. The project was started from [Create React App](https://github.com/facebook/create-react-app), and the standard `npm test` and `npm run build` scripts are available.
