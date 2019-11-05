Don't you have util class with miscellaneous support methods to check application specific state of the session?  
Session wrapper would be good place to encapsulate them, exposing neat and lovely API to be used in test.

	import static org.junit.runners.model.MultipleFailureException.assertEmpty;

	@DroolsSession("classpath:/org/droolsassert/logicalEvents.drl")
	public class ExtensionTest {
		
		@Rule
		public ExtendedDroolsAssert drools = new ExtendedDroolsAssert();
		
		@AssertRules
		@Test(expected = RuntimeException.class)
		public void testInt() throws Exception {
			drools.insertAndFire(new RuntimeException("Something reported"));
			drools.assertNoErrors();
		}
		
		public static class ExtendedDroolsAssert extends DroolsAssert {
			
			private ObjectMapper yaml = new ObjectMapper(new YAMLFactory());
			
			@Override
			protected String factToString(Object fact) {
				try {
					return yaml.writeValueAsString(fact);
				} catch (JsonProcessingException e) {
					throw new RuntimeException("Cannot format to yaml", e);
				}
			}
			
			public void assertNoErrors() throws Exception {
				assertEmpty(new ArrayList<Throwable>(getObjects(Throwable.class)));
			}
		}
	}
