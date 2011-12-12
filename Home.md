Feel free to add useful stuff here.

[Example command reference](https://github.com/facebook/php-webdriver/wiki/Example-command-reference)

# session() params necessary for different browsers.
## for htmlunit:
`$web_driver = new WebDriver();
$session = $web_driver->session('htmlunit', array('javascriptEnabled' => true, 'version' => '3.6'));`