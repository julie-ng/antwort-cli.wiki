Because a single email requires various files, we have created a command for you to automatically created required templates.

## Basic Commands

### `new [email_id]`

To create a new email, we use the `new` command like so:

```bash
$ antwort new newsletter
      create  assets/css/newsletter
      create  assets/css/newsletter/responsive.scss
      create  assets/css/newsletter/styles.scss
      create  assets/images/newsletter
      create  emails/newsletter/index.html.erb
```

---

### `build [email_id]`

When you are ready to test your Email HTML, you will want to inline your CSS and replace images with absolute URLs. Use the `build` command to do this.

```bash
$ antwort build login-confirm
    create  build/login-confirm-20150715201452/source/styles.css
    create  build/login-confirm-20150715201452/source/responsive.css
    create  build/login-confirm-20150715201452/source/login-confirm.html
    create  build/login-confirm-20150715201452/login-confirm.html
```

* builds include the timestamp as a suffix
* the `source` subfolder contains compiled HTML **without** inlined CSS

#### Options

|Flag | Shortcut | Description
|:--|:--|:---|
|`--all` | `-a` | Builds all emails |
|`--partials` | `-p` | Inlines Partials. See [preserving logic](/julie-ng/antwort-cli/wiki/Preserving-Logic) for more details.|
|`--css-style` | `-o` | Toggles [Sass output style](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#output_style). Possible values: `expanded`, `nested`, `compact`, or `compressed`. |

---

### `remove [email_id]`

Use `remove` command to delete an email and its files. You can run `$ antwort remove newsletter` instead of individually deleting the files in various folders.

You will be prompted to confirm delete. This *cannot be undone*.

```bash
$ antwort remove foo
Are you sure you want to delete 'foo', including its css, images and data? (y/n) y
      remove  assets/data/foo.yml
      remove  assets/css/foo
      remove  assets/images/foo
      remove  emails/foo
```

---

### `server`

Antwort comes with a server to preview your emails in development.

```bash
$ antwort server
```

And now open `http://localhost:9292` in a browser to preview your emails. The main page will list your emails.

#### Live Reload

Enable Live reload by starting guard, after which your browser will automatically refresh when you edit any HTML or CSS file.

```bash
$ bundle exec guard
```

## All Commands

To view all commands available to Antwort, run `antwort help`:
```
  antwort build [email_id]     # Builds email markup and inlines CSS from source
  antwort help [COMMAND]       # Describe available commands or one specific command
  antwort init [project_name]  # Initializes a new Antwort Email project
  antwort list                 # Lists all emails in the ./emails directory by id
  antwort new [email_id]       # Creates a new email template
  antwort prune                # Removes all files in the ./build directory
  antwort remove [email_id]    # Removes an email, incl. its assets, styles and data
  antwort send [email_id]      # Sends built email via SMTP
  antwort server               # Starts http://localhost:9292 server for coding and previewing emails
  antwort upload               # Uploads email assets to AWS S3
  antwort version              # Ouputs version number
```