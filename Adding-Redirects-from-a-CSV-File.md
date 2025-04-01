Redirects from a CSV file can be added using this command:

```
wp wpcom-legacy-redirector import-from-csv --csv=/tmp/my_redirects.csv
```
## CSV File Path

The CSV file (in this example, `/tmp/my_redirects.csv`) can be local, or uploaded to your host. Each host is different, but you may find you need a file path like `/var/www/wp-content/uploads/my_redirects.csv` or similar to access it.

## CSV Contents

The CSV file should consist of the **from** URL (without a domain, and including preceding slash, and including any multisite subsite path), followed by the **destination** address. Each redirect pair should be on its own line. Here are two redirects

```
/old/legacy/path,/shiny/new/path
/another-legacy-path,http://my-other-domain.com/other-path
```

The plugin will create a redirect from each source/legacy path to the destination address specified.

## Destination Addresses
The destination address in the CSV import method can be one of: a Post ID, a relative path, or an absolute URL.

The destination value is passed to [wp_safe_redirect](https://web.archive.org/web/20201029134413/http://codex.wordpress.org/Function_Reference/wp_safe_redirect) internally, so be sure it’s a valid local address. If you want to redirect to other external domains, you can safelist that domain by filtering `allowed_redirect_hosts` in your theme:

```php
add_filter( 'allowed_redirect_hosts', function( $hosts ) {
  $hosts[] = 'my-other-domain.com';
  $hosts[] = 'www.my-other-domain.com';

  return $hosts;
});
```