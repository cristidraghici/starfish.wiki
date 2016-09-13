# Common objects
## Objects to keep and refactor

- common.php
- csrf.php
- curl.php
- encrypt.php
- epoch.php
- http.php
- jsonrpc.php
- proxy.php

## Deprecated/To be replaced

- captcha.php
- extjs.php
- ftp.php
- googlemaps.php
- gooletranslate.php
- html.php
- localization.php
- pagination.php
- scramble.php
- scraper.php
- tpl.php
- w2ui.php
- wordpress.php

### Better solutions needed
- templating system
- localization
- pagination
- scraping

### Ideas
- some of the removed packages will be replaced by existing packages which solve the problem out of the box;
- Starfish needs a directory structure that will include the possibility for creating modules composed by multiple files;

# System objects

## Keep and refactor
- database.php
- email.php
- errors.php
- files.php
- logs.php
- parameters.php
- routes.php

## Deprecated

- helpers.php

# New objects
- object which will manage the project files and be able to generate one file with the created application (including images and other types of files), using an artisan like command from laravel;