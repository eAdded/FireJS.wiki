
**Plugins** are a way of expanding and customizing the use of FireJS.

## Registering

Plugins can be registered to FireJS using `firejs.yml` file.

```yaml
plugins:
  - example-plugin
```
## Types

There are 2 types of plugins in FireJS

<details>
<summary><b>PagePlugin</b></summary>
<br/>
<p>
Using PagePlugin one can do per page actions, like providing paths and content for dynamic pages or editing the webpack config for the page.

**Constructor** requires to call the `super` function with the name of the respective page.

```typescript
constructor() {
   super("index.js");
}
```

***

**onBuild** function is triggered before rendering and after webpack compiler finishes the build. The `renderPage` callback is used to provide path and content for the page.

```typescript
async onBuild(renderPage: (path: string, content: any) => void, ...extra: any): Promise<void> {}
```

***

**initWebpack** function is triggered before instantiating the webpack compiler. The `webpackConfig` object is used to tweak webpackConfig.

```typescript
initWebpack(webpackConfig: WebpackConfig) {}
```
</p>
</details>

<details>
<summary><b>GlobalPlugin</b></summary>
<br/>
<p>

</p>
</details>

One can write plugins by exporting a class which extends a Plugin Interface, much like writing react class components by extending `React.Component`.
