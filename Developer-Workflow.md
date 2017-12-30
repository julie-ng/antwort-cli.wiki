Now that you understand how to organize and manage your emails, it's time to create emails. Antwort splits your workflow into three major components.

## 1. Coding Emails

### Development Server

To preview your HTML and CSS, we have provided a handy local development server to help you:

  - compile your SASS into CSS
  - compile your templates
  - mock emails with test data from your `data` directory

To start the Antwort server, run:

```bash
$ antwort server
```

And now open `http://localhost:9292` in a browser to preview your emails. You noticed the main page will list your emails.


#### Email Titles via Front Matter

At the top of an email template you will see:

```yaml
---
title: Newsletter
---
```

which is <a href="http://jekyllrb.com/docs/frontmatter/" target="_blank">Front Matter</a> (valid YAML data set between triple-dashed lines). In the example above, the title attribtue appears in the `<title>` attribute of the generated HTML and is shown as the title when listing emails on the server.


### LiveReload

If you wish to preview your code changes live, run:

```bash
$ bundle exec guard
```

Once a browser views an email, any changes made to your CSS and HTML will automatically live refresh in your browser.


### Stylesheets and Sass

Antwort uses [SASS](http://sass-lang.com/documentation/file.SASS_REFERENCE.html) with SCSS syntax to build its CSS.

* __Shared Styles__  
  Shared styles are found in the `assets/css/shared` folder and you'll find:
    - `base.scss` shared desktop styles, e.g. header, footer
    - `reset.scss` various normalizations of Email clients.
    - `responsivee.scss` mobile styles and media queries

* __Desktop__  
  Each email has their own `styles.scss` for any styles that will be inlined.

* __Mobile__  
  Each email also has their own `responsive.scss`, where you should place your mobile styles, which are *not* inlined.

### Templating and Data

#### Layout

There is no need to include a doctype for every Email. We DRY up our code with a default layout: `views/layout.erb`. Inside that file you will notice a line <code><%= yield ></code> and any code in your email specific template will be injected here.

You can overwrite this in the template's front matter, for example:

```yaml
---
layout: false
---
```

If you set it to any value other than false, the server will look for a file with that name in the `views` folder.


#### Partials

You can separate parts of emails to be included in multiple emails via partials. For example, if you had a `emails/shared/_header.html.erb`, you could include it like so:

```erb
<%= partial :'emails/shared/header' %>
```

- Note the convention or starting partials with an underscore
- The path given to partial is relative to project root.

#### Data

In many emails, you will have variables, for example a user's name for a greeting: `Hello {FIRST_NAME}`.

Antwort lets you map out whatever data you need via [YAML](http://www.yaml.org/) files:

For example, when you create a new antwort project, you will have a `data/demo.yml` file:

```yaml
people:
  - name: 'Peter'
  - name: 'Paul'
  - name: 'Mary'
```

which will create instance variables for you. So our *people* node is accessible via `@people`. Then you could loop through and output each name.

```erb
<ul>
  <% @people.each do |p| %>
    <li><%= p[:name] %></li>
  <% end %>
</ul>
```

which outputs:

```html
<ul>
  <li>Peter</li>
  <li>Paul</li>
  <li>Mary</li>
</ul>
```

This is just a simple example. Better real life examples include:

- Footer data, e.g. social media with title, username, image, links, etc.
- E-Commerce newsletters with featured products including name, category, price, link, etc.

## 2. Compiling Emails

When you are ready to start testing your emails, you will need to build it:

1. Inline the CSS found in `styles.scss`
2. Move the mobile styles in `responsive.scss` into a `<style>` tag in the Email's `<head>` tag.
3. Prefix `<img>` sources with `ASSET_SERVER` as defined in your `.env` file.

### The Build

Antwort provides the `build` command for this. For example, you can build a "demo" email like so:

```bash
$ antwort build demo
    Compiling css...
    Compiling html...
    Inlining css...
    Cleaning up markup...
    Build demo-20141026211400 successful.
```

Now if you will find a new folder: `build/demo-20141026211400/`, which is defined by the email name and a timestamp.

Inside there is a `build.html`, whose output you can use for testing.

Within that folder there is also a `source` folder that includes the compiled ERB and SASS templates, but the CSS isn't inlined yet for debugging purposes.

#### Cleaning the build

If you find your build directory ballooning, you can empty it like so:

```bash
$ antwort prune
```

### Uploading images

If you configure AWS in your `.env` file, you can have antwort automatically upload your assets to S3 for you. For more information, type:

```bash
$ antwort upload [EMAIL_ID]
```

## 3. Testing Emails

Now that you have a `build.html` antwort can help you do quick sends via SMTP for testing. This is helpful if you have to do manual testing for certain clients.

To find out more, type:

```bash
$ antwort help send
```

If you send an email without specifying an email to send, it will just default to the last `build.html` in the latest build, by alphabetical order.
