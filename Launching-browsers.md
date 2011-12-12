# session() params necessary for different browsers.

## [HTMLUnit](http://code.google.com/p/selenium/wiki/HtmlUnitDriver)
<code>
$web_driver = new WebDriver();
$session = $web_driver->session('htmlunit', array('javascriptEnabled' => true, 'version' => '3.6'));
</code>