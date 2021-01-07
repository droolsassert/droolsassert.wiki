Here is Jbehave alternative for [springIntegration](https://github.com/droolsassert/droolsassert/blob/dev/droolsassert/src/test/resources/org/droolsassert/springStories/springIntegration.story) junit test.  

You can run the story with the following

    @RunWith(SpringJUnit4ClassRunner.class)
    @ContextConfiguration(classes = { AppConfig.class })
    public class JbehaveSpringStories extends InjectableEmbedder {
        
        @Autowired
        private ApplicationContext appContext;
        @Autowired
        private SpringContextAwareDroolsAssertSteps springContextAwareDroolsAssertSteps;
        
        @Override
        @Test
        public void run() {
            Embedder embedder = injectedEmbedder();
            embedder.useConfiguration(configuration());
            embedder.useStepsFactory(stepsFactory());
            embedder.runStoriesAsPaths(storyPaths());
        }
        
        public Configuration configuration() {
            return new MostUsefulConfiguration()
                    .useStoryParser(new RegexStoryParser(new ExamplesTableFactory(new LoadFromClasspath(this.getClass()), new TableTransformers())))
                    .useStoryReporterBuilder(new StoryReporterBuilder()
                            .withCodeLocation(codeLocationFromClass(this.getClass()))
                            .withDefaultFormats().withFormats(TXT)
                            .withReporters(springContextAwareDroolsAssertSteps)
                            .withFailureTrace(true));
        }
        
        public InjectableStepsFactory stepsFactory() {
            return new SpringStepsFactory(configuration(), appContext);
        }
        
        protected List<String> storyPaths() {
            return new StoryFinder().findPaths(codeLocationFromClass(this.getClass()), "**/springStories/*.story", "");
        }
        
        public static class AppConfig {
            @Bean
            public RestTemplate restTemplate() {
                return new RestTemplate();
            }
            
            @Bean
            public SpringContextAwareDroolsAssertSteps springContextAwareDroolsAssertSteps() {
                return new SpringContextAwareDroolsAssertSteps();
            }
        }
        
        public static class SpringContextAwareDroolsAssertSteps extends DroolsAssertSteps<DroolsAssert> implements ApplicationContextAware {
            
            private ApplicationContext appContext;
            
            @Override
            public void setApplicationContext(ApplicationContext appContext) throws BeansException {
                this.appContext = appContext;
            }
            
            @Override
            protected Object resolveSpringService(String name) {
                return appContext.getBean(name);
            }
        }
    }

Additional dependencies required

    <dependency>
        <groupId>org.jbehave</groupId>
        <artifactId>jbehave-core</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.jbehave</groupId>
        <artifactId>jbehave-spring</artifactId>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.dataformat</groupId>
        <artifactId>jackson-dataformat-yaml</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.yaml</groupId>
        <artifactId>snakeyaml</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-joda</artifactId>
        <scope>test</scope>
    </dependency>
