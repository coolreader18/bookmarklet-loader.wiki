# Welcome to the Bookmarklet Loader wiki!
I have no idea how to make a wiki, so I'm just going to lay everything out on this page and arrange it later.

## What's in the code?
What defines a bookmarklet in the eyes of the parser is two things:
1. A multiline comment that starts with `/* @bookmarklet`.
1. A chain of single line comments, starting with `// ==Bookmarklet` and ending with `// ==/Bookmarklet==`.

Use the first one if you're developing a new bookmarklet, it's much simpler and allows you to start with `/* @bookmarklet @preserve` if you're using [UglifyJS2, 3 or ES](https://github.com/mishoo/UglifyJS) to minify it; if you minify it with `--comments` it'll keep it in the minified version.

Once you've got that, you can add some metadata. The possible values are:
* `@name <project name>`
* `@author <project author>`
* `@description <description>`
* `@version <current version>`
* `@repository <project repo>`
* `@url <project url>`
* `@email <project email>`
* `@license <project license>`

In addition, there are two special options:
* `@script <script url>`
* `@style <css url>`

These load a script or stylesheet into the current page, run it through the parser if it's a script, and then run your bookmarklet. In addition, you can also do `@script/style dir <script/stylesheet name> [<script/stylesheet version>]`, which fetches a JSON file from this repository and matches the name, replaces the url in it with either the given version or the most recent version...

basically, you can import scripts or stylesheets by name.

## How to load a bookmarklet
So, if you don't want to just use the [website](https://coolreader18.github.io/bookmarklet-loader), you can make your own loading system, here are the functions of `window.BMLoader`, in order of how frequently you'd use it:
* `getGithub("<user>/<repo>/<path or not>/file.min.js")`: this gets the latest version of the given GitHub repository, then fetches the file from there with https://cdn.rawgit.com.
* `loadBookmarklet/*or loadScript with v2.2.2 or above*/(<script url>)`: loads a bookmarklet straight from a url.
* ``processScript(`<script text>`)``: Loads a bookmarklet just from its text.

And other, non-loading functions:
* ``parseScript(`<script text>`)``: Returns an object with information about the parsed bookmarklet.
* `getGithub("<user>/<repo>/<path or not>/file.min.js")`: Returns a https://cdn.rawgit.com link to the file.

### Warning: if you distribute the bookmarklet with `loadGithub`, and make a release for that repository either from another branch that doesn't have the file or with the file location changed, it will no longer work.
