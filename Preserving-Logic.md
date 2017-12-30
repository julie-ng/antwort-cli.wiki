We use modular components and YAML data to build and inline CSS for complex HTML emails. Antwort also lets you inline your partials and preserve logic in templates.

## Use `--partials` flag

Use the `--partials` or shortcut `-p` flags with the [`build` command](/julie-ng/antwort-cli/wiki/Commands#build-email_id) to inline partials.

```bash
$ antwort build --partials newsletter
    create  build/newsletter-20151202102454/source/inline.css
    create  build/newsletter-20151202102454/source/include.css
    create  build/newsletter-20151202102454/source/newsletter.html
    create  build/newsletter-20151202102454/newsletter.html
    create  build/newsletter-20151202102454/_intro.html
    create  build/newsletter-20151202102454/_photos.html
    create  build/newsletter-20151202102454/_newsletter.html
```

In addition to the files created by the [`build` command](/julie-ng/antwort-cli/wiki/Commands#build-email_id), the `--partial` flag adds additional files:


- all files prefixed with an underscore `_` have logic preserved.
- `_newsletter.html` inlined markup, with logic preserved, not to be confused with `newsletter.html`, which is complete HTML.


#### Accuracy Warning

When building partials, Antwort will also output this warning to the terminal:

```
    ** NOTE: Accuracy of Inlinied Partials **
    Partials do not have access to the full DOM tree. Therefore, nested CSS selectors, e.g. ".layout td",
    may not be matched for inlining. Always double check your code before use in production!
```

Inlining incomplete markup without data will **always be imperfect**. Antwort helps you move templates into your email production system. But test thoroughly and compare with the built HTML.

## Syntax

Antwort converts ruby's ERB syntax into syntax most resembling <a href="http://twig.sensiolabs.org" target="_blank">Twig</a>. Use this guide to compare and understand subtle differences and Antwort's limitations.

### Variables

Antwort preserves various Types, which look as expected.

- Strings
- Integers
- Hashes/Objects
- Arrays

Ruby Hashes and multidimensional Arrays are converted to use the `.` notation, for example:

| ERB | Result |
|:--|:--|
| `foo[:bar]` | `{{ foo.bar }}` |
| `foo['bar']` | `{{ foo.bar }}` |
| `foo["bar"]` | `{{ foo.bar }}` |
| `foo[:bar][:cat]` | `{{ foo.bar.cat }}` |

---

### Output

Output uses double curly braces `{{ … }}` wrappers around code.

#### String Interpolation

Twig and Ruby use the same syntax for string interpolation. So the only difference are the wrappers.

| ERB | Result |
|:--|:--|
| `<%= "color: #{foo};" %>` | `{{ "color: #{foo};" }}` |

---

### Statements

Statements generally use curly braces and percent symbol `{% … %}` wrappers around code, for example:

```twig
{% user.merge!({clear: true}) %}
```

---

### Helpers

In general, helpers are treated like statements (not output) and wrapped with `{% … %}`

- Ruby specific `partial` is replaced with more generic `include`
- Ruby specific `locals:` is replaced with `with:`
- Helpers are treated like statements (not output) and wrapped with `{% … %}`

#### `partial`

```erb
<%= partial :'foo' %>
<%= partial :'foo', locals: @bar %>
```

becomes

```twig
{% include 'foo' %}
{% include 'foo' with: @bar %}
```

#### `button`

```erb
<%= button 'Subscribe', 'https://antwort.co', color: 'blue', align: 'center' %>
```

becomes

```twig
{% button 'Subscribe', 'https://antwort.co', color: 'blue', align: 'center' %}
```


#### `image_tag`

```erb
<%= image_tag "#{user}-photo.jpg", width: 10, height: 10, alt: 'Caption' %>
```

becomes

```twig
{% image_tag "#{user}-photo.jpg", width: 10, height: 10, alt: 'Caption' %}
```

---

### Assignments

Assignments are prefixed with `set`, which explicitly states code intention.


| ERB | Result |
|:--|:--|
|`<% foo = bar %>`  | `{% set foo = bar %}` |
|`<% foo = [1,2] %>`  | `{% set foo = [1,2] %}` |

---

### Conditionals

Antwort supports the following:

| ERB | Result |
|:--|:--|
| `<% if … %>` | `{% if … %}` |
| `<% unless … %>` | `{% if !(…) %}` |
| `<% elsif %>` | `{% elseif %}` |
| `<% else %>` | `{% else %}` |
| `<% end %>` | `{% end %}` |


Note:

- Ruby-specific `unless` conditional is converted to universal negator `!`
- We do not match Twig's `{% endif %}` and use `{% end %}` instead

---


### Loops

#### `each`

Example:

```erb
<% cats.each do |cat| %>
  …
<% end %>
```

becomes

```twig
{% for cat in cats %}
  …
{% end %}
```


#### `each_with_index`

behaves similarly to `each` but references index like so:

```erb
<% cats.each_with_index do |cat, i| %>
  <%= i %>
<% end %>
```

becomes

```twig
{% for cat in cats with: {@index: i} %}
  {{ i }}
{% end %}
```

---

### Comments

Antwort allows for various placement of the `#` placement:

| ERB | Result |
|:--|:--|
|`<%# foo %>`  | `{# foo #}` |
|`<% # foo %>` | `{# foo #}` |
|`<% #foo %>`  | `{# foo #}` |
|`<%#= foo %>` | `{#= foo #}` |
|`<%# foo bar == cat %>` | `{# foo bar == cat #}`|


## Limitations

When inlining partials, be aware of the following limitations:

### Incomplete DOM Tree

Nested selectors may not work because partials do not have a complete DOM tree when inlined. For example, this will not be inlined:

CSS:

```css
table.product .title {
  font-size: 20px;
}
```

Partial:

```erb
<tr>
  <td class="title"><%= name %></td>
</tr>
```

Instead consider using longer selectors, e.g. `.product-title`.

### ERB Shorthand

Certain Ruby best practices are great for legibility, but may cause problems when we try to convert syntax to something twig-like. Take extra care when doing so, for example:

```erb
<%= partial :foo if bar? %>
```


### Conditionals on Single Line

Currently inlining CSS mangles conditionals on one line. At this time, you will have to compare the built emails with source code by hand. Example where inlining does not preserve logic:

```erb
<table<% if defined? align %> align="<%= align %>"<% end %>></table>
```
