To **Lazy Load** a component you need to **check** if you are rendering on the **server** or on the **browser**. Below is an example depicting a common use case

*index.js*
```jsx
import React, {Suspense, createElement} from "react"

export default () => {
    return (
        <div>
            {
                !window.__SSR__ &&
                <Suspense fallback={<div>Loading...</div>}>
                    <div>
                        {createElement(React.lazy(() => import("../lazy.js")))}
                    </div>
                </Suspense>
            }
            <h1>I am not lazy</h1>
        </div>
    );
}
```

*lazy.js*
```jsx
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
|   |   index.js
| lazy.js
```