# VitePress Bug Reproduction Repository

This repository is created to reproduce a bug in VitePress that occurs when setting `srcDir` to a directory outside the project root.

## Bug Description

When `srcDir` is configured to point to a path outside the project root, the following error occurs during the build process:

```
[vite]: Rollup failed to resolve import "vue" from "/path/to/api-examples.md".
This is most likely unintended because it can break your application at runtime.
If you do want to externalize this module explicitly add it to
`build.rollupOptions.external`
```

## Steps to Reproduce

1. Clone this repository
2. Navigate to the `vitepress-example` directory
3. Run `yarn` to install dependencies
4. Run `yarn docs:build` to trigger the error

## Error Output

```
yarn run v1.22.22
warning package.json: No license field
$ vitepress build

  vitepress v1.6.3

x Build failed in 12ms
✖ building client + server bundles...
build error:
[vite]: Rollup failed to resolve import "vue" from "xxxx/vitepress-src-dir-bug/api-examples.md".
This is most likely unintended because it can break your application at runtime.
If you do want to externalize this module explicitly add it to
`build.rollupOptions.external`
[vite]: Rollup failed to resolve import "vue" from "xxxx/vitepress-src-dir-bug/api-examples.md".
This is most likely unintended because it can break your application at runtime.
If you do want to externalize this module explicitly add it to
`build.rollupOptions.external`
```

## Environment Information

- VitePress: v1.6.3
- Node.js: (your version)
- OS: macOS

This repository was created for reporting an issue to the VitePress project.
