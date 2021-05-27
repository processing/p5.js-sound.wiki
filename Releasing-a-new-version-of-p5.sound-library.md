Here's how to release a new version of the p5.sound library

- Compile new versions of the library and set the new version number according to semver
  - Version can be updated in package.json before compiling

- Verify that Reference web pages look ok on the p5.js-website when using the newly compiled library (instructions [here](https://github.com/processing/p5.js-sound/wiki/Documentation))
- Draft a new release https://github.com/processing/p5.js-sound/releases
  - Mention all relevant fixes and changes that are included since the last release (with links to PR’s and shoutouts to contributors as applicable) - use this filter to figure out what has happened since the most recent release: https://github.com/processing/p5.js-sound/pulls?q=is%3Apr+is%3Amerged 
  - Example: https://github.com/processing/p5.js-sound/releases/tag/0.3.12 
  - Attach p5.sound.js and p5.sound.min.js files with the new version numbers
- Make a PR to p5.sound with the newly compiled /lib directory and the description of the release
- Publish the release!

- Make a PR to p5.js replacing with the newly compiled p5.sound.js and p5.sound.min.js files. Include a description of the release in the PR
- Make a PR to p5.js-website replacing with the newly compiled p5.sound.js and p5.sound.min.js files. Include a description of the release in the PR
- ...wait for a new release of p5.js to include our updated version (see https://github.com/processing/p5.js/blob/main/contributor_docs/release_process.md )