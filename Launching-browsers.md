# Launching Different Browsers

## [HTMLUnit](http://code.google.com/p/selenium/wiki/HtmlUnitDriver)
    $web_driver = new WebDriver();
    $session = $web_driver->session('htmlunit', array('javascriptEnabled' => true, 'version' => '3.6'));

## [Firefox](http://code.google.com/p/selenium/wiki/FirefoxDriver)
    $web_driver = new WebDriver();
    $session = $web_driver->session('firefox');
    //can also pass desired capabilities array like with HTMLUnit

## [Internet Explorer](http://code.google.com/p/selenium/wiki/InternetExplorerDriver)
    $web_driver = new WebDriver();
    $session = $web_driver->session('internet explorer');
    //can also pass desired capabilities array like with HTMLUnit