With the **WPCOM Legacy Redirector** plugin, site managers can create redirects for old, or legacy, URLs that now return 404 HTTP response status codes.

Redirect data can be stored in a CSV file OR in a post meta field. With the post meta field method, the resulting redirect is then attached to an existing post (and follows the post through future updates) whereas, with the CSV method, the redirect is attached to a hardcoded URL.

This plugin will not redirect valid URLs. If the URL does not return a 404, the redirect will not trigger, which means it won’t redirect live pages.

If a slug should be a 404 but matches the start of another slug, WordPress will return that instead and the redirect will not trigger.

All redirect bulk-loading needs to be done via WP-CLI commands.

If you have questions about how this plugin will work on your site or if you’d like to have us review your redirect strategy, please contact us before using this plugin.

## How are redirects stored?

Redirects are stored as a custom post type and use the following fields:

* `post_name:` contains the md5 hash of the “from” path or URL
* `post_title:` contains the “from” path or URL (without being hashed)
* `post_parent` (if we’re redirecting to another post ID) OR `post_excerpt` (if we’re redirecting to another URI or absolute URL)

## How are redirects created?
There are three ways to create redirects:

* WP Admin — visit the Redirect Manager → Add Redirect WP Admin screen and add redirects individually.
* [WP-CLI and CSV](https://github.com/Automattic/WPCOM-Legacy-Redirector/wiki/Adding-Redirects-from-a-CSV-File) — create redirects in bulk using a CSV file with the following mapping structure:
* redirect_from_path,(redirect_to_post_id|redirect_to_path|redirect_to_url) .
* [Post Meta Fields](https://github.com/Automattic/WPCOM-Legacy-Redirector/wiki/Adding-Redirects-from-Post-Meta-Fields) — provide the meta_key for posts where the legacy URLs are stored.