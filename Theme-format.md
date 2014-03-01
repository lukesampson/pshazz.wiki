Themes are JSON files that describe plugins and prompt customisations. The themes that come with pshazz are stored in the [themes](https://github.com/lukesampson/pshazz/tree/master/themes) directory, and that's a good place to look for examples.

### Prompt
E.g.:

```json
"prompt": [
	[ "cyan",  "", "$dir " ],
	[ "red",   "", "$git_branch$git_dirty " ],
	[ "green", "", "`$" ]
]
```

This is an array of arrays. The inner array contains three items

```json
[ "foreground color", "background color", "output text" ]
```

The **colors** are limited to console colors. These colors apply to the following output text. You can see what color names are available by running (in powershell):

`[enum]::getvalues([consolecolor])`

The **output text** can contain string literals or variables. See the [Prompt variables](../Prompt-variables) page on the wiki for more information about what variables are supported. You can also use any variables available in your session, e.g. "$env:OS".

### Plugins

E.g.:
```json
"plugins": [ "git", "ssh", "z" ]
```

This line just says that we want to enable the git, ssh and z plugins. See the [plugins](https://github.com/lukesampson/pshazz/tree/master/plugins) directory to see what's available.

### Special plugin variables

##### Git

```json
"git": {
	"prompt_dirty": "*"
}
```

* *prompt_dirty*: a character or string to display when there are uncommitted changes in the working tree. This will be substituted in where the `$git_dirty` variable is used in the prompt output text.

