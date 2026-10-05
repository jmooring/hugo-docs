---
title: ByDate
description: Returns the given page collection sorted by date in ascending order.
params:
  functions_and_methods:
    returnType: page.Pages
    signatures: [PAGES.ByDate]
---

## Usage

The `ByDate` method on a `Pages` object returns the given page collection sorted by the date of each page, as returned by the [`Date`][] method, in ascending order. To sort in descending order, chain the [`Reverse`][] method.

{{% include "/docs/_common/pages-sort-date.md" %}}

## Examples

Sorting by date:

```go-html-template
{{ range .Pages.ByDate }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

Sorting by date in descending order:

```go-html-template
{{ range .Pages.ByDate.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

[`Date`]: /docs/reference/methods/page/date/
[`Reverse`]: /docs/reference/methods/pages/reverse/
