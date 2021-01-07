Change existing and implement new steps.

    public class JbehaveExtentionExample extends JUnitStories {
        
        private ExtendedDroolsAssertSteps steps = new ExtendedDroolsAssertSteps();
        
        @Override
        public Configuration configuration() {
            return new MostUsefulConfiguration()
                    .useStoryParser(new RegexStoryParser(new ExamplesTableFactory(new LoadFromClasspath(this.getClass()), new TableTransformers())))
                    .useStoryReporterBuilder(new StoryReporterBuilder()
                            .withCodeLocation(codeLocationFromClass(this.getClass()))
                            .withDefaultFormats().withFormats(TXT)
                            .withReporters(steps)
                            .withFailureTrace(true));
        }
        
        @Override
        public InjectableStepsFactory stepsFactory() {
            return new InstanceStepsFactory(configuration(), steps);
        }
        
        @Override
        protected List<String> storyPaths() {
            return new StoryFinder().findPaths(codeLocationFromClass(this.getClass()), "**/extendedStories/*.story", "");
        }
        
        public static class ExtendedDroolsAssertSteps extends DroolsAssertSteps<DroolsAssert> {
            
            @Then("no errors reported")
            public void assertNoErrors() throws Exception {
                assertEmpty(new ArrayList<Throwable>(drools.getObjects(Throwable.class)));
            }
            
            @Override
            protected Object resolveVariableFromJson(String type, String expression) {
                return fromJson(mvelProcessor.process(expression), classOf(type));
            }
            
            @Override
            protected Object resolveVariableFromJsonResource(String type, String expression) throws IOException {
                return fromJson(mvelProcessor.process(Resources.toString(resourceResolver.getResource(expression).getURL(), UTF_8)), classOf(type));
            }
            
            @Override
            protected Object resolveValriableFromYaml(String type, String expression) {
                return fromYaml(mvelProcessor.process(expression), classOf(type));
            }
            
            @Override
            protected Object resolveVariableFromYamlResource(String type, String expression) throws IOException {
                return fromYaml(mvelProcessor.process(Resources.toString(resourceResolver.getResource(expression).getURL(), UTF_8)), classOf(type));
            }
        }
    }

Notice mvel snippet in yaml representation and custom step usage

    Complex event processing story
    
    Scenario: definitions
    Given imports 
        org.droolsassert
        org.droolsassert.ComplexEventProcessingTest
    
    Given drools session classpath:/org/droolsassert/complexEventProcessing.drl
    
    Given global stdout is System.out
    
    
    Scenario: test calls connect and disconnect logic stick to events
    Given new session for scenario
    Given variable exception is new RuntimeException('Something reported')
    !-- When insert and fire exception
    Given variable caller1Dial as new Dialing('11111', '22222')
    When insert and fire caller1Dial
    Then activated input call
    Then retracted caller1Dial
    Given variable call as CallInProgress object from the session
    Then assert call.callerNumber equals '11111'
    
    Given variable caller3Dial as Dialing from yaml {
        callerNumber: '33333',
        calleeNumber: '${caller1Dial.calleeNumber}'
    }
    When insert and fire caller3Dial
    Then activated no rules
    Then exist call, caller3Dial
    
    Then no errors reported
    !-- Then there are no scheduled activations
    !-- Then retracted all facts
