# Linting
We use [eslint](http://eslint.org/) to help with code styling and conventions. The goal is to have some consistent styles that nudge all contributors towards good standards/best practices without the need to get nitpicky in code review. It is optional for now, but should be helpful for developers who choose to use it. 

Linting rules are in this file: `src/.eslintrc`.

## Installation

1. If you don't already have `npm` and `grunt` installed, install those.
2. Install eslint: `npm install -g eslint`

## Usage

1. If necessary, update dependencies using `npm install`.
2. Run `grunt lint` to lint the entire `src/` directory (displays linting errors in the directory).
3. You can auto-fix errors on the terminal, with the optional `--fix` flag that will fix some (but not all) linting errors. For example, to fix the errors in `src/audioin.js`, run `eslint src/audioin.js --fix` which will fix all the auto-fixable errors in that file.
4. Alternatively (or for the non-auto-fixable errors), you can open those files and fix those errors manually.

## (Optional but recommended) Get linting hints in your IDE

To get linting hints as you code, you can also install linter tools for your code editor. You will need to look up the instructions for setup in your own editor, but most modern editors support linting.

Some helpful links:
- [eslint integrations](http://eslint.org/docs/user-guide/integrations)
- [EditorConfig](http://editorconfig.org/#download)