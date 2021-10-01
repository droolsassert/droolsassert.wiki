**Spring integration test for [weather.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/weather.drl)**

    @RunWith(SpringRunner.class)
    @ContextConfiguration(classes = { AppConfig.class })
    @DroolsSession("classpath:/org/droolsassert/weather.drl")
    public class SpringIntegrationTest {
        
        @Autowired
        private RestTemplate restTemplate;
        @RegisterExtension
        public DroolsAssert drools = new DroolsAssert();
        
        @Before
        public void before() {
            drools.setGlobal("weatherUrl", "https://samples.openweathermap.org/data/2.5/weather?q=London,uk&appid=b6907d289e10d714a6e88b30761fae22");
            drools.setGlobal("restTemplate", restTemplate);
        }
        
        @Test
        @TestRules(expected = { "Check weather", "Humidity is high" })
        public void testWeatherInLongon() {
            drools.advanceTime(1, HOURS);
            assertEquals(81, drools.getObject(Weather.class).humidity);
        }
        
        public static class AppConfig {
            @Bean
            public RestTemplate restTemplate() {
                return new RestTemplate();
            }
        }
        
        public static class WeatherResponse {
            public Weather main;
        }
        
        public static class Weather {
            public double temp;
            public int pressure;
            public int humidity;
            public double temp_min;
            public double temp_max;
        }
    }

**Output**

	00:00:00 org.droolsassert.SpringIntegrationTest#testWeatherInLongon
	00:00:01 <-- 'Check weather' activated by [InitialFactImpl#730955696]
	00:00:01 --> inserted #1204822967: SpringIntegrationTest.Weather[temp=280.32,pressure=1012,humidity=81,temp_min=279.15,temp_max=281.15]
	00:00:01 <-- 'Humidity is high' activated by [Weather#1204822967]
	Humidity is 81%
