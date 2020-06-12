**Following components allow devs to create fast websites easily**

+ **Link**: Used for navigating pages (in-project only). Preloads page content onMouseEnter event. Preserves history.

+ **Head**: Injects children to head element. A wrapper around react-helmet. Allows SSR.

**Example**

```jsx
import Link from "@eadded/firejs/components/Link"  
import Head from "@eadded/firejs/components/Head";  
export default () => {  
   return (  
    <div>  
      <Head>  
        <title>Index Page</title>  
      </Head>  
      <Link to="/about">Link to About Page</Link>  
    </div>  
   )
}
```