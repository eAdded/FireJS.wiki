FireJS treats all the files in the **pages** dir as URL routes. A page `about.js` will be translated to `/about`.

The following comparison will help you understand better.

```
└─── pages                                   
|    - index.js                                 /
|    - about.js                                 /about
|    └─── contact                               
|         - index.js                            /contact
|         - facebook.js                         /contact/facebook
```

