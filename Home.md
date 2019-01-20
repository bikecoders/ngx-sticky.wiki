# Development tips

To have a nice development environment, to use a local build of the directive instead of the package hosted on NPM, you should put these lines on your file `/tsconfig.json`

```json
"paths": {
  "ngx-sticky-directive": [
    "./dist/sticky-directive"
  ]
}
```

But first you should make the build of the directive with `npm run sticky:build`.

>  **Do not forget remove the lines after you finish**