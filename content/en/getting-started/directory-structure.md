---
title: Directory structure
description: An overview of Hugo's directory structure.
keywords: []
---

Each Hugo project is a directory, with subdirectories that contribute to  content, structure, behavior, and presentation.

## Project skeleton

Hugo generates a project skeleton when you create a new project. For example, this command:

```sh
hugo new project my-project
```

Creates this directory structure:

```tree
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
├── themes/
└── hugo.toml         <-- project configuration
```

Depending on requirements, you may wish to organize your project configuration into subdirectories:

```txt
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── config/           <-- project configuration
│   └── _default/
│       └── hugo.toml
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
└── themes/
```

When you build your project, Hugo creates a `public` directory, and typically a `resources` directory as well:

```txt
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── config/
│   └── _default/
│       └── hugo.toml
├── content/
├── data/
├── i18n/
├── layouts/
├── public/       <-- created when you build your project
├── resources/    <-- created when you build your project
├── static/
└── themes/
```

## Directories

Each of the subdirectories contributes to content, structure, behavior, or presentation.

`archetypes`
: The `archetypes` directory contains templates for new content. See [details](/docs/concepts/archetypes/).

`assets`
: The `assets` directory contains global resources typically passed through an asset pipeline. This includes resources such as images, CSS, Sass, JavaScript, and TypeScript. See [details](/docs/concepts/asset-pipelines/).

`config`
: The `config` directory contains your project configuration, possibly split into multiple subdirectories and files. For projects with minimal configuration or projects that do not need to behave differently in different environments, a single configuration file named `hugo.toml` in the root of the project is sufficient. See [details](/docs/reference/configuration/introduction/#configuration-directory).

`content`
: The `content` directory contains the markup files and page resources that comprise the content of your project. See [details](/content-management/organization/).

`data`
: The `data` directory contains data files (JSON, TOML, YAML, or XML) that augment content, configuration, localization, and navigation. See [details](/docs/concepts/data-sources/).

`i18n`
: The `i18n` directory contains translation tables for multilingual projects. See [details](/content-management/multilingual/).

`layouts`
: The `layouts` directory contains templates to transform content, data, and resources into a complete website. See [details](/docs/concepts/template-types/).

`public`
: The `public` directory contains the published website, generated when you run the `hugo build` or `hugo server` commands. Hugo recreates this directory and its content as needed. See [details](/getting-started/usage/#build-your-project).

`resources`
: The `resources` directory contains cached output from Hugo's asset pipelines, generated when you run the `hugo build` or `hugo server` commands. By default this cache directory includes CSS and images. Hugo recreates this directory and its content as needed.

`static`
: The `static` directory contains files that will be copied to the `public` directory when you build your project. For example: `favicon.ico`, `robots.txt`, and files that verify website ownership. Before the introduction of [page bundles](g) and [asset pipelines](g), the `static` directory was also used for images, CSS, and JavaScript.

`themes`
: The `themes` directory contains one or more [themes](g), each in its own subdirectory.

## Unified file system

Hugo creates a [unified file system](g), allowing you to mount two or more directories to the same location. For example, let's say your home directory contains a Hugo project in one directory, and shared content in another:

```tree
home/
└── user/
    ├── my-project/
    │   ├── content/
    │   │   ├── books/
    │   │   │   ├── _index.md
    │   │   │   ├── book-1.md
    │   │   │   └── book-2.md
    │   │   └── _index.md
    │   ├── themes/
    │   │   └── my-theme/
    │   └── hugo.toml
    └── shared-content/
        └── films/
            ├── _index.md
            ├── film-1.md
            └── film-2.md
```

You can include the shared content using [mounts](g). In your project configuration:

{{< code-toggle file=hugo >}}
[[module.mounts]]
source = 'content'
target = 'content'

[[module.mounts]]
source = '../shared-content'
target = 'content'
{{< /code-toggle >}}

> [!NOTE]
> Defining a custom mount replaces the default mounting for that [component](g). To overlay an external directory on top of the project default, you must explicitly mount both.

After mounting, the unified file system has this structure:

```tree
home/
└── user/
    └── my-project/
        ├── content/
        │   ├── books/
        │   │   ├── _index.md
        │   │   ├── book-1.md
        │   │   └── book-2.md
        │   ├── films/
        │   │   ├── _index.md
        │   │   ├── film-1.md
        │   │   └── film-2.md
        │   └── _index.md
        ├── themes/
        │   └── my-theme/
        └── hugo.toml
```

When two or more files share the same path, the version in the highest layer takes precedence. In the example above, if the `shared-content` directory contains `books/book-1.md`, it is ignored because the project's `content` directory is the first (highest) mount.

You can mount directories to `archetypes`, `assets`, `content`, `data`, `i18n`, `layouts`, and `static`. See [details](/docs/reference/configuration/modules/#mounts).

You can also mount directories from Git repositories using modules. See [details](/docs/concepts/modules/).

## Symbolic links

{{% glossary-term "symbolic link" %}}

Do not use symbolic links in your project or its [modules](g), including themes, other than those that a package manager creates in the `node_modules` directory. Their behavior differs between operating systems, and many tools do not show which files and directories are symbolic links. On Windows, Git may check out a symbolic link as a plain text file that contains the path of the target, and Hugo treats it as an ordinary file. Also avoid directory junctions on Windows. Hugo treats them as symbolic links.

To add files or directories from another location to the unified file system, mount them instead. Use a relative path for the `source` of each mount so that the configuration works on every computer.

Hugo does not follow most symbolic links in a project or its modules. This prevents a module from reading files outside of itself. Hugo handles symbolic links according to these rules:

- Within a mount, Hugo ignores a file or directory that is a symbolic link, and ignores everything below a directory that is a symbolic link. This applies to the project and to each module.
- In the project configuration, the `source` of a mount can be a symbolic link or can be below a directory that is a symbolic link.
- In a module configuration, Hugo ignores a mount if its `source` is a symbolic link or is below a directory that is a symbolic link. For a `source` that begins with `node_modules/` and that Hugo finds in the project's `node_modules` directory, Hugo allows symbolic links that resolve to a path within the project, such as those that pnpm creates, and ignores those that resolve to a path outside the project.
- The root directory of a module, such as a directory in the project's `themes` directory, can be a symbolic link. If a module resides within another module, such as in the `_vendor` directory of a module, the build fails if the root directory of the module, or any directory between it and the root directory of the other module, is a symbolic link.
- When Hugo reads the configuration files or the `resources` directory of a module, it ignores symbolic links. The [`hugo mod vendor`][] command does not copy symbolic links.
- The [`os.FileExists`][], [`os.ReadFile`][], and [`os.Stat`][] functions treat a symbolic link as a file that does not exist. The [`os.ReadDir`][] function returns an empty slice when reading a directory that is a symbolic link. When reading other directories, it includes entries for symbolic links, but other `os` functions treat these entries as paths that do not exist.

Some asset functions follow symbolic links, subject to the [`node.permissions.allowRead`][] security setting:

- The [`css.PostCSS`][], [`css.TailwindCSS`][], and [`js.Babel`][] functions run Node.js tools that follow symbolic links. When the Node permission model is enabled, the build fails if any allowed path contains a symbolic link whose target is outside of the allowed paths, even if nothing imports it.
- The [`css.Build`][], [`css.Sass`][], [`js.Batch`][], and [`js.Build`][] functions follow symbolic links when they import files from outside the `assets` directory, such as files in the `node_modules` directory. The build fails if an imported file resolves to a path outside of the allowed paths.

## Theme skeleton

Hugo generates a functional theme skeleton when you create a new theme. For example, this command:

```sh
hugo new theme my-theme
```

Creates this directory structure (subdirectories not shown):

```tree
my-theme/
├── archetypes/
├── assets/
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
└── hugo.toml
```

Using the unified file system described above, Hugo mounts each of these directories to the corresponding location in the project. When two files have the same path, the file in the project directory takes precedence. This allows you, for example, to override a theme's template by placing a copy in the same location within the project directory.

If you are simultaneously using components from two or more modules, and there's a path collision, the first mount takes precedence.

[`css.Build`]: /docs/reference/functions/css/build/
[`css.PostCSS`]: /docs/reference/functions/css/postcss/
[`css.Sass`]: /docs/reference/functions/css/sass/
[`css.TailwindCSS`]: /docs/reference/functions/css/tailwindcss/
[`hugo mod vendor`]: /docs/reference/commands/hugo_mod_vendor/
[`js.Babel`]: /docs/reference/functions/js/babel/
[`js.Batch`]: /docs/reference/functions/js/batch/
[`js.Build`]: /docs/reference/functions/js/build/
[`node.permissions.allowRead`]: /docs/reference/configuration/security/#nodepermissionsallowread
[`os.FileExists`]: /docs/reference/functions/os/fileexists/
[`os.ReadDir`]: /docs/reference/functions/os/readdir/
[`os.ReadFile`]: /docs/reference/functions/os/readfile/
[`os.Stat`]: /docs/reference/functions/os/stat/
