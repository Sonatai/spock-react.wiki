If you want to add a new page, you must create a new Markdown or Custom page in the `pages folder`. In addition, you must import the page in `App.tsx` and create a new route.

You find the [pages folder](https://github.com/Sonatai/spock-react/tree/main/src/pages) in `root > src > pages`.
You find the [App.tsx](https://github.com/Sonatai/spock-react/blob/main/src/App.tsx) in `root > src > App.tsx`. 

## How to add a new markdown page
Create a new Markdown file in the pages folder:
![image](https://github.com/Sonatai/spock-react/assets/11456320/b5b9009d-256d-401e-b276-6afc7bedacfc)

The common Github Markdown is supported. In addition, you must import the Markdown file in the App.tsx, create a new route and pass the Markdown file to the MarkdownPage component:

Import as:
```tsx
import tableExample from './pages/example.md';
```

Add route as:

```tsx
...
<Routes>
...
    <Route
      path="/example"
      element={<MarkdownPage filePath={tableExample} />}
     />
...
</Routes>
...
```

## How to add a new custom page
TODO: Description how to add a new CustomPage

