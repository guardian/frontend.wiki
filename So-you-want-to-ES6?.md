## ES6 on dotcom

The JS source for dotcom has been split between `static/src/javascripts` and `static/src/javascripts-legacy` for the past while. The app bundles from both locations, but `legacy` contains the current, older version of our code, while non-`legacy` is a modern environment that matches our ambition for our JS:

- all files are transpiled using `babel-preset-env` ( includes things all the way up to`async/await` etc)
- [Flow](https://flowtype.org) is enabled. Non-feature modules like `/lib/*` have typing enforced on them. Typing feature modules is encouraged although not required.
- much  stricter linting:
  - based on [Airbnb’s config/guide](https://github.com/airbnb/javascript)
  - certain modules are disallowed, e.g.
     - `lodash` methods that are available natively
     - polyfills that polyfill.io will provide (e.g. `Promise`)
- formatting is taken care of by [`prettier`](https://github.com/prettier/prettier)
- tests live alongside their module:

```bash
/$.js
/$.spec.js
```

We think that `static/src/javascripts` is now set up and ready to receive modern, clean JS. 

# 🛠 Converting files
Everyone who has said they want to help converting has been allocated a group of modules in [`tools/es5to6.json`](https://github.com/guardian/frontend/blob/master/tools/es5to6.json). If there's a module you particularly want to convert, just swap it in the JSON for one of yours, move it the top of your list and PR the change before converting it (the script won't run if your master is not clean).

At its most basic, converting a module simply means moving one of your allocated files from `static/src/javascripts-legacy` to the same location in `static/src/javascripts` and getting the linting to pass.

However, there are a few tools that can do most of the grunt work, and we really want to keep as much of the git history as possible.

So to (hopefully) make it easier, and to standardise the process, we’ve written a script that combines those tools, and, in the best scenario, means you just have to check the results and PR them.

### Simple way

The easiest way to convert something is to just run the following from frontend root:

```bash
make es6 
```

It will automatically pick your next module for you, apply the changes and commit them one by one in a new branch. If something goes wrong, it will outline any outstanding steps that will need to be done manually.

### Specific way

If there's an individual file you want to convert, you can run:

```bash
make es6 file=path/to/file.js
```

The path should be one from `es5to6.json`.

When conversion is complete, everything lints and you’re happy, create a PR as normal. It’s important to bear in mind that it is still your PR – the script is there to help but the output is not guaranteed fault-free...

If you want really good peace of mind, write/update a test, and add Flow 😅.

## 🎩 Code-style
Code-style is governed by `prettier` and the lint rules. We want very much want to avoid code-style debates in PRs – if it’s possible for you to push it then you're good to go. 

If something needs to be changed, it should be agreed and captured in a lint rule (either by editing the config or [adding a rule](https://github.com/guardian/frontend/tree/master/dev/eslint-plugin-guardian-frontend)).

These are some examples of rules we’ve enabled: 

**Named module exports only.** In order to generate a more stable and greppable API, you should only create named exports: 
	
```js
// bad
export default "hi";

// good
export const hi = "hi";

// good
const hi = "hi";
export { hi };
```
While AMD and ES6 coexist, modules that only export one thing may look a little weird, but will be fine in ES6:

```js
// x.js
export const x = "x";

// legacy
define(["./x"], function(x) {
    alert(x.x);
});

// ES6
import { x } from "./x";
alert(x);


```


**Prefer arrow function expressions** (unless binding requires you to use `function`). This disambiguates the two types of function by internal context and arguably creates more readable code:

```js
// bad
function a(q: string, w: string, e: ?number): String {
    return q + w + e;
}

// good
const a = (q: string, w: string, e: ?number): String => q + w + e;


```

## 💉 Tests for converted files
Tests for files in `static/src/javascripts` should sit alongside their module, are written in ES6 and are run by [Jest](https://facebook.github.io/jest), not Karma. They run alongside the legacy karma ones as normal, with `make test`.

Adding/converting a test to use Jest makes a couple of useful things possible.

You can run a single test with: 

```bash
yarn test regex_for_test_file
```

More usefully, you can run Jest in watch mode using: 

```bash
make test-watch
```

The value of this is that following a change, Jest will only re-run tests that it needs to, not the entire suite. This should make writing tests far less painful.

We’ll be working to move our current tests over in the coming weeks, however we encourage you to move any current test (or add a new one) for the module you’re converting, if it’s not too tricky 😅.

### Test-only exports
Where a module has exports specifically for testing, we've plumped for the following pattern:

```js
// a.js
const makeA = () => 'a';
const a = makeA();
export { a };
export const _ = { makeA };

// a.spec.js
import { a, _ } from './a';
const { makeA } = _;
```

This should make sure tree-shaking will get us only what need in production.

## 🤷‍♀️ Weirdness

If you find something funny-looking while checking a module, please don't fix it as part of the conversion PR. Conversion could add bugs by itself, which will be easier to isolate if we stick to conversion alone. 

If you find something you want to change, you can either just do it immediately afterwards, or insert one of the following hash comments, which we will use to revisit the code once conversion is complete:

- `// #?` this code looks like it's redundant or could be improved. 
- `// #es6` this code is necessary for the module to work in AMD-world, but should be removed once full conversion is complete.

If you want to clean it up yourself after converting it, go ahead 😃.

If you find a module that can be safely deleted, e.g. it's:

- not used anywhere any more
- is only used once and not really worth abstracting

then please do move/delete it.

# 🐿 Working with the new files
Since the new location adds Flow and harder linting, you may notice more errors when validating. 

`make fix` will still deal with most formatting issues, but setting up Flow and eslint in your IDE will may make life a lot simpler (especially if you set it up to run `eslint --fix` on save).

## IntelliJ
In preferences, set your `Languages & Frameworks > JavaScript` to `Flow`. 

For eslint integration, see:

- https://blog.jetbrains.com/webstorm/2016/08/using-external-tools

## Atom
There are a couple of plugins for the linter package in atom that make flow and linting very easy to use (especially ‘fix on save’):

- https://atom.io/packages/flow-ide
- https://atom.io/packages/linter-eslint

## Other IDEs

A full list of `eslint` integrations is available at:

- http://eslint.org/docs/user-guide/integrations#editors

# 🙀 FAQS
- [Why are the flow-typed lib defs checked in?](https://github.com/flowtype/flow-typed#why-do-i-need-to-commit-the-libdefs-that-flow-typed-installs-for-my-project)
- [What are the Flow types? (Flowtype cheatsheet)](http://www.saltycrane.com/blog/2016/06/flow-type-cheat-sheet/)

# 👹 Problems
### `You have no more modules to convert!` 
If you get this the first time you try `make es6`, we've got your Git username wrong. Please raise a PR updating your name in `tools/es5to6.json` and `tools/es5to6-files-per-user.js` with the result of running `git config user.name` – thanks!

### `lebab` fails in `matchFunctionDeclaration`

`make es6` may fail with the following error:

```
6. Convert contents to ES6
npm run -s lebab -- static/src/javascripts/bootstraps/enhanced/identity-common.js
/Users/simon_adcock/workspace/frontend/node_modules/lebab/lib/transform/class/matchFunctionDeclaration.js:10
      className: node.id.name,
                        ^

TypeError: Cannot read property 'name' of null
    at exports.default (/Users/simon_adcock/workspace/frontend/node_modules/lebab/lib/transform/class/matchFunctionDeclaration.js:10:25)
```

This happens when the module you are attempting to convert exports an anonymous function as the `default`. You can fix this by manually giving the function a name, and then re-running `lebab`, e.g.

```
$ npm run -s lebab -- static/src/javascripts/bootstraps/enhanced/identity-common.js
```

Note that you will then have to manually run the rest of the `make es6` steps.