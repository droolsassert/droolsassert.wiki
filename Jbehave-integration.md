Look at Jbehave alternatives for respective junit tests: [droolsAssert](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/stories/droolsAssert.story), [complexEventProcessing](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/stories/complexEventProcessing.story), [temporalReasoning](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/stories/temporalReasoning.story), [complexName](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/stories/complexName.story).  

This is how you can run those stories

    public class JbehaveStories extends JUnitStories {
        
        private DroolsAssertSteps<DroolsAssert> droolsAssertSteps = new DroolsAssertSteps<>();
        
        @Override
        public Configuration configuration() {
            return new MostUsefulConfiguration()
                    .useStoryParser(new RegexStoryParser(new ExamplesTableFactory(new LoadFromClasspath(this.getClass()), new TableTransformers())))
                    .useStoryReporterBuilder(new StoryReporterBuilder()
                            .withCodeLocation(codeLocationFromClass(this.getClass()))
                            .withDefaultFormats().withFormats(TXT)
                            .withReporters(droolsAssertSteps)
                            .withFailureTrace(true));
        }
        
        @Override
        public InjectableStepsFactory stepsFactory() {
            return new InstanceStepsFactory(configuration(), droolsAssertSteps);
        }
        
        @Override
        protected List<String> storyPaths() {
            return new StoryFinder().findPaths(codeLocationFromClass(this.getClass()), "**/stories/*.story", "");
        }
    }

Additional dependencies required

    <dependency>
        <groupId>org.jbehave</groupId>
        <artifactId>jbehave-core</artifactId>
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
