Ref: https://www.microsoft.com/web/downloads/platform.aspx
Ref: https://getcomposer.org/download/

This plugin uses Composer as a dependency manager. There is an installer for Windows but sometimes it doesn't work. Here's how to get everything set up:

1. Go to MS Web Platform Installer and install PHP 8
1. Add a folder for composer, say `C:\Dev\Composer` but it could be anything
1. Add that folder to your PATH
1. Create `composer.bat` in that folder with this content: `@php "%~dp0composer.phar" %*`
1. Open a terminal and run:
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

Now you're good to go with Composer installed and set in path. You can run `composer install` in the orez-wp folder, for example, to update the `lib` folder before zipping the plugin.