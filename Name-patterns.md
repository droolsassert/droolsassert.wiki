**Name patters for [complex name test, ${with}(and)[or].drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/complex%20name%20test,%20%24%7Bwith%7D(and)%5Bor%5D.drl)**

    @DroolsSession("classpath:/org/droolsassert/complex name * ${with}(*)[or].drl")
    public class ComplexNameTest {
        
        @RegisterExtension
        public DroolsAssert drools = new DroolsAssert();
        
        @Test
        @TestRules(value = "atomic int rule", ignore = "* ${with}(and)[??]<>")
        public void testInt() {
            drools.insertAndFire(new AtomicInteger(), new AtomicLong());
            assertEquals(1, drools.getObject(AtomicInteger.class).get());
            assertEquals(1, drools.getObject(AtomicLong.class).get());
        }
    }

[AntPathMatcher](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/AntPathMatcher.html) is used for matching.
