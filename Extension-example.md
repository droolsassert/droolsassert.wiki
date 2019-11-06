Don't you have util class with miscellaneous support methods to check application specific state of the session for your tests?  
Session wrapper would be good place to encapsulate them, exposing neat and lovely API to be used in tests.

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

Output

    --> inserted: ---
    cause: null
    stackTrace:
    - methodName: "testInt"
      fileName: "ExtensionTest.java"
      lineNumber: 23
      className: "org.droolsassert.ExtensionTest"
      nativeMethod: false
    - methodName: "invoke0"
      fileName: "NativeMethodAccessorImpl.java"
      lineNumber: -2
      className: "sun.reflect.NativeMethodAccessorImpl"
      nativeMethod: true
    - methodName: "invoke"
      fileName: "NativeMethodAccessorImpl.java"
      lineNumber: 62
      className: "sun.reflect.NativeMethodAccessorImpl"
      nativeMethod: false
    - methodName: "invoke"
      fileName: "DelegatingMethodAccessorImpl.java"
      lineNumber: 43
      className: "sun.reflect.DelegatingMethodAccessorImpl"
      nativeMethod: false
    - methodName: "invoke"
      fileName: "Method.java"
      lineNumber: 498
      className: "java.lang.reflect.Method"
      nativeMethod: false
    - methodName: "runReflectiveCall"
      fileName: "FrameworkMethod.java"
      lineNumber: 50
      className: "org.junit.runners.model.FrameworkMethod$1"
      nativeMethod: false
    - methodName: "run"
      fileName: "ReflectiveCallable.java"
      lineNumber: 12
      className: "org.junit.internal.runners.model.ReflectiveCallable"
      nativeMethod: false
    - methodName: "invokeExplosively"
      fileName: "FrameworkMethod.java"
      lineNumber: 47
      className: "org.junit.runners.model.FrameworkMethod"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "InvokeMethod.java"
      lineNumber: 17
      className: "org.junit.internal.runners.statements.InvokeMethod"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "ExpectException.java"
      lineNumber: 19
      className: "org.junit.internal.runners.statements.ExpectException"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "DroolsAssert.java"
      lineNumber: 318
      className: "org.droolsassert.DroolsAssert"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "DroolsAssert.java"
      lineNumber: 310
      className: "org.droolsassert.DroolsAssert$1"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "RunRules.java"
      lineNumber: 20
      className: "org.junit.rules.RunRules"
      nativeMethod: false
    - methodName: "runLeaf"
      fileName: "ParentRunner.java"
      lineNumber: 325
      className: "org.junit.runners.ParentRunner"
      nativeMethod: false
    - methodName: "runChild"
      fileName: "BlockJUnit4ClassRunner.java"
      lineNumber: 78
      className: "org.junit.runners.BlockJUnit4ClassRunner"
      nativeMethod: false
    - methodName: "runChild"
      fileName: "BlockJUnit4ClassRunner.java"
      lineNumber: 57
      className: "org.junit.runners.BlockJUnit4ClassRunner"
      nativeMethod: false
    - methodName: "run"
      fileName: "ParentRunner.java"
      lineNumber: 290
      className: "org.junit.runners.ParentRunner$3"
      nativeMethod: false
    - methodName: "schedule"
      fileName: "ParentRunner.java"
      lineNumber: 71
      className: "org.junit.runners.ParentRunner$1"
      nativeMethod: false
    - methodName: "runChildren"
      fileName: "ParentRunner.java"
      lineNumber: 288
      className: "org.junit.runners.ParentRunner"
      nativeMethod: false
    - methodName: "access$000"
      fileName: "ParentRunner.java"
      lineNumber: 58
      className: "org.junit.runners.ParentRunner"
      nativeMethod: false
    - methodName: "evaluate"
      fileName: "ParentRunner.java"
      lineNumber: 268
      className: "org.junit.runners.ParentRunner$2"
      nativeMethod: false
    - methodName: "run"
      fileName: "ParentRunner.java"
      lineNumber: 363
      className: "org.junit.runners.ParentRunner"
      nativeMethod: false
    - methodName: "run"
      fileName: "JUnit4TestReference.java"
      lineNumber: 86
      className: "org.eclipse.jdt.internal.junit4.runner.JUnit4TestReference"
      nativeMethod: false
    - methodName: "run"
      fileName: "TestExecution.java"
      lineNumber: 38
      className: "org.eclipse.jdt.internal.junit.runner.TestExecution"
      nativeMethod: false
    - methodName: "runTests"
      fileName: "RemoteTestRunner.java"
      lineNumber: 459
      className: "org.eclipse.jdt.internal.junit.runner.RemoteTestRunner"
      nativeMethod: false
    - methodName: "runTests"
      fileName: "RemoteTestRunner.java"
      lineNumber: 678
      className: "org.eclipse.jdt.internal.junit.runner.RemoteTestRunner"
      nativeMethod: false
    - methodName: "run"
      fileName: "RemoteTestRunner.java"
      lineNumber: 382
      className: "org.eclipse.jdt.internal.junit.runner.RemoteTestRunner"
      nativeMethod: false
    - methodName: "main"
      fileName: "RemoteTestRunner.java"
      lineNumber: 192
      className: "org.eclipse.jdt.internal.junit.runner.RemoteTestRunner"
      nativeMethod: false
    localizedMessage: "Something reported"
    message: "Something reported"
    suppressed: []

    --> fireAllRules
