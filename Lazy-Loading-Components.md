To **Lazy Load** a component you need to **check** if you are rendering on the **server** or on the **browser**. Below is an example depicting a common use case

*index.js*
```jsx
export default () => {
    return (
        <div>
            {
                !!!window.__SSR__ &&
                <Suspense fallback={<div>Loading...</div>}>
                    <div>
                        {React.createElement(React.lazy(() => import("../lazy.js")))}
                    </div>
                </Suspense>
            }
        </div>
    );
}
```

*lazy.js*
```
export default () => {
    return (
        <div>
            I am a very lazy component
        </div>
    );
}
```

**dir structure**

```
| 
| _ pages
|   | index.js
|lazy.js
```