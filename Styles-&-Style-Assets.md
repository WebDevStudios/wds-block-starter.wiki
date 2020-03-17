# Setting Up Style Assets
By default the webpack config will look for any file named `style.scss` or `editor.scss` located in the `/src` directory. Webpack will then take all of the files that it found and generate a `style.scss` which is composed all of all located `style.scss` files. Then it will create an `editor.css` which is composed of all located `editor.scss` files.

_**NOTE: Until Webpack 5 is released importing styles directly into the javascript files is not recommended. Changes on how to handle this update will be provided once it's available.**_

## Style Enqueues
The following assets from the `/build` directory will be enqueued if they're present.
- `style.css` will be enqueued on the frontend.
- `editor.css` will be enqueued in the editor.

## Recommended Practices
- Keep style grouped with the component or block
- Be mindful of how styles will work in coordination with a WordPress theme