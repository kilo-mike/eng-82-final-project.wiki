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