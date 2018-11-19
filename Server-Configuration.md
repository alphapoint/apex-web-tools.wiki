Most operators choose to let AlphaPoint host their front ends, but you may choose to control your own web server or run a parallel staging server to aid in your own development and customiztion efforts. In any case, this page provides guidance on how to host APEX Web on your own web server.

APEX Web is a typical single page app (SPA), in that it uses `window.history` to modify the browser history to give the appearance of browsing to different routes, when in fact the user never leaves the app. The app knows how to respond to a route like `/login`, but the web server, on its own, does not unless there is a file in the web root called `login`. Without additional configuration your web server will respond with a 404 (not found) when requesting a route like `/login` or even when hitting refresh in the browser while using the app. 

To correct for this default behavior, it's necessary to add a little bit of extra configuration to route all 404s to `/index.html` or `/`, where APEX Web can take over. The way you accomplish this varies depending on your server configuration. 

# IIS

AlphaPoint's own web servers use IIS, so your APEX Web instance should include something like the following Web.config for the `<rewrite>` section:

```
<?xml version="1.0"?>
<configuration>
  <system.webServer>
    ...
    <rewrite>
      <rules>
        <rule name="React Routes">
          <match url="(.*)" />
          <conditions>
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/" />
        </rule>
        ...
      </rules>
    </rewrite>
  </system.webServer>
</configuration>

```

The above rule rewrites all requests to `/` unless the request is for a file (`IsFile`) or a directory (`IsDirectory`).

# Apache

With the Apache web server, you can use mod_rewrite to try to respond with the requested file, but fall back to responding with a default HTML file when the resource does not exist.

```
RewriteEngine On
# set the base URL prefix
RewriteBase /
# for requests for index.html, just respond with the file
RewriteRule ^index\.html$ - [L]
# if requested path is not a valid filename, continue rewrite
RewriteCond %{REQUEST_FILENAME} !-f
# if requested path is not a valid directory, continue rewrite
RewriteCond %{REQUEST_FILENAME} !-d
# if you have continue to here, respond with index.html
RewriteRule . /index.html [L]
```

# Nginx

With Nginx, you can use try_files to serve the HTML file. This will attempt to serve the file at the provided `$uri`, but if that does not exist, it will fall back to the `index.html` file.

```
server {
  ...
  location / {
    try_files $uri /index.html;
  }
}
```