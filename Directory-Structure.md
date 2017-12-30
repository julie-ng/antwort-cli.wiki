Antwort organizes your code into reusable components, accelerating up your email development and making code maintenance easier.

Once you've started a new project by running `antwort init PROJECT_NAME`, you will see a file structure that looks like this:

```
  .
  +-- .env
  +-- assets
  |   +-- css
  |   +-- images
  +-- build
  +-- data
  +-- emails
  +-- views
```

#### Subfolders per Email

Antwort organizes code by its kind. Within each folder, a subfolder is created per Email. For example, if we create a new email named `newsletter` with the `new` command, Antwort automatically creates the following files for you:

```bash
$ antwort new newsletter

    create  assets/css/newsletter
    create  assets/css/newsletter/responsive.scss
    create  assets/css/newsletter/styles.scss
    create  assets/images/newsletter
    create  emails/newsletter/index.html.erb
```

## `assets/`

The assets directory includes subfolders for your images and stylesheets.

#### Stylesheets

  * By default Antwort uses [SCSS](http://sass-lang.com/).
  * Use the `assets/css/shared/styles.scss` folder for shared styles.

#### Images

  * Images are separated by email.
  * Shared images belong in the `shared` folder.

## `build/`

The `build` directory contains compiled emails with inlined CSS, which are send-ready. For more information, see [the `build` command](/julie-ng/antwort-cli/wiki/Commands#build-email_id).

By default, this folder is *excluded* from your git repository.

## `data/`

When designing Email systems, we often create emails with dynamically content. For example, a purchase receipt for one user might contain 2 products, while another user has 5.

Antwort uses YAML data, which can be accessed by your email templates.

Example YAML data:

```yaml
purchased:
  - item: 'apple'
    qty: 5
  - item: 'orange'
    qty: 2
  - item: 'banana'
    qty: 1
```

## `emails/`

Antwort creates a subfolder per Email template, each which contains an `index.html.erb`, that contains your HTML markup.

## `views/`

This folder contains files that the Antwort server and compiler needs, which are optionally customizable. These are the most important and relevant files:

* __`views/layout.erb`__  
  This file is used as an overall container for your emails, for example a header and footer.

* __`views/markup/_button.html.erb`__  
  Edit this file if you want to change the `button` helper markup.

* __`views/markup/_image_tag.html.erb`__  
  Edit this file if you want to change the `image_tag` helper markup.