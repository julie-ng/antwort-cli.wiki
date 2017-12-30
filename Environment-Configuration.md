Before you can use some features of Antwort, you will need to configure certain options.

## `.env`

* Store all your project configuration in a `.env` file in the YAML format
* A new Antwort project will include a `.env.sample` as a template for you to start from.
* Do **not** be commit this file into your git repository because it includes sensitive information like login credentials.

### Building emails (required)

When developing emails, the code uses _local_ references to the images. Email HTML requires that we use _absolute_ URLs for our images. If you use your own content server, enter the URL (included prefixed subdirectory if necessary):

```
ASSET_SERVER:           https://example.s3.amazonaws.com
```

### Uploading images to s3 (optional)

```
AWS_ACCESS_KEY_ID:      {{aws_access_key_id}}
AWS_SECRET_ACCESS_KEY:  {{aws_secret_access_key}}
AWS_BUCKET:             example
FOG_REGION:             eu-west-1
```

### Sending test emails (optional)

```
SMTP_SERVER:            smtp.mandrillapp.com
SMTP_PORT:              587
SMTP_USERNAME:          {{username}}
SMTP_PASSWORD:          {{password}}
SMTP_DOMAIN:            {{domain}}
SEND_TO:                {{default_recipient}}
```