## Purpose
This page describes how to get up and running for development.

## Setting up local environment
1. Make sure you have vscode installed
1. Clone repositories
    - perlick/markdown-preview-editor
    - perlick/ckeditor5
1. Open the markdown-preview-editor directory as a workspace in vscode
1. press F5 to open a new instance of vscode with your local copy of the extension installed. See vscode [documentation](https://code.visualstudio.com/api/get-started/your-first-extension) for more info. Hint: make sure you have npm installed

## Making changes to the custom ckeditor package
The markdown-preview-editor (MPE) uses a custom fork of the ckeditor5 package called ckeditor-build-vsce (CBV). By default, MPE will point at the version of CBV that is hosted on npm. If you want to test changes you make to your local copy of CBV, you have to run the following commands in your markdown-preview-editor repository.
1. look at the package.lock file dependencies section. it should say something like `"ckeditor5-build-vsce": "^29.0.0"`
1. run `npm uninstall ckeditor5-build-classic`
1. run `npm install <path-to-local-ckeditor>`
    - The `<path-to-local-ckeditor>` is not the top level CBV repo. It should be the `packages/ckeditor5-build-classic` directory. 
1. Now, your `package.lock` file should contain a dependency like `"ckeditor5-build-vsce": "file:../ckeditor5/packages/ckeditor5-build-classic"`. 
1. After making changes to the CBV package, run `npm run build` to rebuild the CBV package with you changes
1. The changes you made to this repo will now be used by the MPE extension in the vscode test environment when you press F5.