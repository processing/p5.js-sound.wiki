The documentation that appears at https://p5js.org/reference/#/libraries/p5.sound is all generated automatically from inline comments.

This happens once a new version of the p5.sound library is merged into the p5.js repo and included in a [release](https://github.com/processing/p5.js/releases).

You can write documentation by following the [p5.js documentation guide](https://github.com/processing/p5.js/blob/master/developer_docs/inline_documentation.md). The only difference is that you'll be modifying source files that live here, in the p5.sound repo (i.e. `p5.js-sound/src/...`).

You can generate and view what your documentation changes will look like on the p5 website documentation from within the [p5.js repo](https://github.com/processing/p5.js). First, clone the p5.js repo and install all packages. Then,

1. Build a new version of p5.sound.js from the p5.js-sound repo
2. Move that file to your local p5.js repo, replacing `p5.js/libs/addons/p5.sound.js`
3. Follow the instructions [here](https://github.com/processing/p5.js/blob/master/developer_docs/inline_documentation.md#generating-documentation) for generating documentation:
> To preview it locally, run grunt yui:dev and view it as http://localhost:9001/docs/reference/.