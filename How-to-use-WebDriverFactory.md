Test needs these at the top:

```
    static WebDriver driver;
    static WebDriverFactory webDriverFactory;

    public static final EnumSet<WebDriverTypes> normalTypes = EnumSet.of(WebDriverTypes.CHROME, WebDriverTypes.EDGE);
    public static EnumSet<WebDriverTypes> headlessTypes = EnumSet.of(WebDriverTypes.CHROME_HEADLESS);

    @BeforeAll
    static void setup(){
        webDriverFactory = new WebDriverFactory();
    }
```

Running a test with all normal browsers:
```
    @ParameterizedTest
    @MethodSource("normalTypesTest")
    @DisplayName("Test all normal types")
    void testAllDriverTypes(WebDriverTypes webDriverType){
        driver = webDriverFactory.getWebDriver(webDriverType);
        driver.get("http://localhost:8080");
        Assertions.assertEquals("http://localhost:8080/login", driver.getCurrentUrl());
    }

    private static Set<WebDriverTypes> normalTypesTest(){
        return normalTypes;
    }
```

Running a test with all headless browsers:
```
    @ParameterizedTest
    @MethodSource("headlessTypesTest")
    @DisplayName("Testing headless")
    void testingHeadless(WebDriverTypes webDriverType) {
       driver = webDriverFactory.getWebDriver(WebDriverTypes.CHROME_HEADLESS);
       driver.get("http://localhost:8080");
        Assertions.assertEquals("http://localhost:8080/login", driver.getCurrentUrl());
    }

    private static Set<WebDriverTypes> headlessTypesTest(){
        return headlessTypes;
    }
```

Running a test with just one browser:
```
   @Test
    @DisplayName("Testing with one browser")
    void testingWithOneBrowser() {
        driver = webDriverFactory.getWebDriver(WebDriverTypes.CHROME);
        driver.get("http://localhost:8080");
        Assertions.assertEquals("http://localhost:8080/login", driver.getCurrentUrl());
    }
```
There are 3 versions of getWebDriver. Just specifying the driver type provides a 500x1200 window.

The dimensions can also be specified by passing in the width and height respectively after the device type:
```
    @Test
    @DisplayName("Testing a specific window size")
    void testingASpecificWindowSize() {
        driver = webDriverFactory.getWebDriver(WebDriverTypes.CHROME, 500, 1000);
        driver.get("http://localhost:8080");
        Assertions.assertEquals(new Dimension(500,1000), driver.manage().window().getSize());
    }
```

The device can also be specified by passing in a device from the DeviceTypes enum:
```
    @ParameterizedTest
    @EnumSource(DeviceTypes.class)
    @DisplayName("Testing all devices")
    void testingAllDevices(DeviceTypes device) {
        driver = webDriverFactory.getWebDriver(WebDriverTypes.CHROME, device);
        driver.get("http://localhost:8080");
        Assertions.assertEquals("http://localhost:8080/login", driver.getCurrentUrl());

    }
```

New devices can easily be added by a tester inside the enum.



Closing all windows and the service (make sure factory is declared on class level)
```
    @AfterEach
    void closeBrowser() {
        driver.close();
    }


    @AfterAll
    static void tearDown() {
        webDriverFactory.endAllServices();
    }
}
```