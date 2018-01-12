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

These load a script or stylesheet into the current page, run it through the parser if it's a script, and then run your bookmarklet. In addition, you can also do `@script/style dir <script/stylesheet name> [<script/stylesheet version>], which fetches a JSON file from this repository and matches the name, replaces the url in it with either the given version or the most recent version...

basically, you can import scripts or stylesheets by name.

### TODO: How to use the BMLoader object