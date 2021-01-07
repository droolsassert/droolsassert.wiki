Session wrapper would be good place to encapsulate application specific session checks exposing neat and lovely API for the test. Enhance existing stuff.

    import static org.apache.commons.lang3.exception.ExceptionUtils.getStackTrace;
    import static org.droolsassert.util.JsonUtils.fromYaml;
    import static org.droolsassert.util.JsonUtils.toYaml;
    import static org.junit.runners.model.MultipleFailureException.assertEmpty;
    import org.droolsassert.util.MvelProcessor;

    @DroolsSession("classpath:/org/droolsassert/complexEventProcessing.drl")
    public class ExtensionTest {
        
        @Rule
        public ExtendedDroolsAssert drools = new ExtendedDroolsAssert();
        
        @Test(expected = RuntimeException.class)
        public void testNoErrors() throws Exception {
            drools.insertAndFire(new RuntimeException("Something reported"));
            drools.assertNoErrors();
        }
        
        @Test
        @TestRules(expected = {})
        public void testInsertFromYaml() throws Exception {
            drools.insertFromYaml(Trade.class, "classpath:/org/droolsassert/trade.yaml");
            drools.fireAllRules();
        }
        
        public static class ExtendedDroolsAssert extends DroolsAssert {
            
            private MvelProcessor mvelProcessor = new ExtendedMvelProcessor();
            
            public void assertNoErrors() throws Exception {
                assertEmpty(new ArrayList<Throwable>(getObjects(Throwable.class)));
            }
            
            public FactHandle insertFromYaml(Class<?> type, String resource) {
                try {
                    return super.insert(fromYaml(mvelProcessor.process(Resources.toString(resourceResolver.getResource(resource).getURL(), UTF_8)), type)).get(0);
                } catch (IOException e) {
                    throw new RuntimeException(format("Cannot insert %s from %s", type.getSimpleName(), resource));
                }
            }
            
            @Override
            protected String factToString(Object fact) {
                return fact instanceof Throwable ? getStackTrace((Throwable) fact) : fact.getClass().getSimpleName() + SPACE + toYaml(fact);
            }
        }
        
        public static class ExtendedMvelProcessor extends MvelProcessor {
            
            @Override
            protected ParserContext parserContext() throws Exception {
                ParserContext parserContext = super.parserContext();
                parserContext.addImport("businessDay", ExtendedMvelProcessor.class.getMethod("businessDay", int.class));
                return parserContext;
            }
            
            @Override
            protected Map<String, Object> executionContext() {
                Map<String, Object> executionContext = super.executionContext();
                executionContext.put("T0", businessDay(0));
                executionContext.put("T1", businessDay(1));
                executionContext.put("T2", businessDay(2));
                executionContext.put("T3", businessDay(3));
                return executionContext;
            }
            
            public static LocalDate businessDay(int shift) {
                LocalDate result = LocalDate.now();
                while (isNonWorkingDay(result))
                    result = result.plusDays(1);
                for (int i = 0; i < shift; i++) {
                    result = result.plusDays(1);
                    while (isNonWorkingDay(result))
                        result = result.plusDays(1);
                }
                return result;
            }
            
            public static boolean isNonWorkingDay(LocalDate result) {
                return result.getDayOfWeek() == SATURDAY || result.getDayOfWeek() == SUNDAY;
            }
        }
        
        public static class Trade {
            public LocalDate tradeDate;
            public LocalDate settlementDate;
        }
    }

**trade.yaml**

    {
        tradeDate: '${T0}',
        settlementDate: '${businessDay(24)}'
    }

**Output**

    00:00:00 --> inserted: Trade ---
    tradeDate: "2020-02-24"
    settlementDate: "2020-03-27"

    00:00:00 --> fireAllRules
    00:00:00 --> inserted: java.lang.RuntimeException: Something reported
        at org.droolsassert.ExtensionTest.testNoErrors(ExtensionTest.java:34)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:50)
        at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
        at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:47)
        at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
        at org.junit.internal.runners.statements.ExpectException.evaluate(ExpectException.java:19)
        at org.droolsassert.DroolsAssert.evaluate(DroolsAssert.java:539)
        at org.droolsassert.DroolsAssert$1.evaluate(DroolsAssert.java:527)
        at org.junit.rules.RunRules.evaluate(RunRules.java:20)
        at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:325)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:78)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:57)
        at org.junit.runners.ParentRunner$3.run(ParentRunner.java:290)
        at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:71)
        at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:288)
        at org.junit.runners.ParentRunner.access$000(ParentRunner.java:58)
        at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:268)
        at org.junit.runners.ParentRunner.run(ParentRunner.java:363)
        at org.eclipse.jdt.internal.junit4.runner.JUnit4TestReference.run(JUnit4TestReference.java:86)
        at org.eclipse.jdt.internal.junit.runner.TestExecution.run(TestExecution.java:38)
        at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.runTests(RemoteTestRunner.java:459)
        at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.runTests(RemoteTestRunner.java:678)
        at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.run(RemoteTestRunner.java:382)
        at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.main(RemoteTestRunner.java:192)

    00:00:00 --> fireAllRules
