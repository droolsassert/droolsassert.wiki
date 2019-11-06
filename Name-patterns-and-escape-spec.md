**Name patters and escape spec** for <a href="https://github.com/droolsassert/droolsassert/blob/master/src/test/resources/org/droolsassert/complex%20name%20test%20%24%7Bwith%7D(and)%5Bor%5D.drl">complex name test ${with}(and)[or].drl</a>

	@DroolsSession("classpath:/org/droolsassert/complex name * ${with}(*)[or].drl")
	public class ComplexNameTest {
		
		@Rule
		public DroolsAssert drools = new DroolsAssert();
		
		@Test
		@AssertRules(value = "atomic int rule", ignore = "complex name * \\$\\{with\\}\\(and\\)\\[__\\]")
		public void testInt() {
			drools.insertAndFire(new AtomicInteger(), new AtomicLong());
			assertEquals(1, drools.getObject(AtomicInteger.class).get());
			assertEquals(1, drools.getObject(AtomicLong.class).get());
		}
	}