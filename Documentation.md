The documentation that appears at https://p5js.org/reference/#/libraries/p5.sound is all generated automatically from inline comments. This happens once a new version of the p5.sound library is merged into the p5.js repo and included in a [release](https://github.com/processing/p5.js/releases).

You can write documentation by following the [p5.js documentation guide](https://github.com/processing/p5.js/blob/master/contributor_docs/inline_documentation.md). The only difference is that you'll be modifying source files that live here, in the p5.sound repo (i.e. `p5.js-sound/src/...`). Then, you'll move over to the p5.js repo to generate and view what your documentation changes will look like.

### Preview documentation

1. Clone the p5.js-sound repo and install all packages.
2. Build a new version of `p5.sound.js` by running `grunt` in the p5.js-sound repo.
3. Move that file to your local p5.js repo, replacing `p5.js/lib/addons/p5.sound.js`
4. Now that the p5.sound.js file is in the p5.js repo, follow the instructions [here](https://github.com/processing/p5.js/blob/master/contributor_docs/inline_documentation.md#generating-documentation) for generating documentation in the p5.js repo:

    > Run `grunt yui:build` once first to generate all local files needed

    > To preview it locally, run `grunt yui:dev` and view it as [http://localhost:9001/docs/reference/](http://localhost:9001/docs/reference/).

    (p5.js-sound documentation will appear at http://127.0.0.1:9001/docs/reference/#/libraries/p5.sound)

--OR-- use [this node.js script](https://gist.github.com/therewasaguy/1e397ff8762323372c2d32fd93bafb91) that attempts to automate ^.


--OR-- use [this node.js script](https://gist.github.com/therewasaguy/e6ee64ca3d46ed5cc88898196c77050f) if you want to bring in the p5.js-website repo, too.