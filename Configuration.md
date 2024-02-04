EasyServe has an easy-to-understand configuration system, all you need to do is edit the `config.php` file. If you need to reset your configuration for any reason, please use config.example.php in the root directory of this repository.

`$content_dir` is used to set where all of the content for EasyServe to serve will be stored, if there is not an index file in this directory, EasyServe will throw an error.

`$mode` is used to set what mode EasyServe will operate in. This can be either Markdown (`$mode = "md"`) or HTML (`$mode = "html"`), using the Markdown mode will result in the requested Markdown file to be parsed and served using a simple boilerplate page made with bootstrap. The HTML mode will just serve the HTML file that was requested.