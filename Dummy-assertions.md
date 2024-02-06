**Dummy assertions example [test](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/java/org/droolsassert/DroolsAssertTest.java) for [rules.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/rules.drl)**

Any `AtomicInteger` or `AtomicLong` will be incremented on insertion. Session is created for `rules.drl`, both `before` and `after` rules will not be used while assertion in all test methods.

    @DroolsSession(resources = {
            "classpath*:/org/droolsassert/rules.drl",
            "classpath*:/com/company/project/*/{regex:.*.(drl|dsl|xlsx|gdst)}",
            "classpath*:/com/company/project/*/ruleUnderTest.rdslr" },
            ignoreRules = { "before", "after" },
            logResources = true)
    public class DroolsAssertTest {
    
        @RegisterExtension
        public DroolsAssert drools = new DroolsAssert();

When AtomicInteger is inserted then inital value 0 is incremented and the only 'atomic int rule' is activated. Notice the object is found in the session by it's class, `getObject` method will throw an exception if there will be zero or more than one instance of the class.

        @Test
        @TestRules(expected = "atomic int rule")
        public void testInt() {
            drools.insertAndFire(new AtomicInteger());
            assertEquals(1, drools.getObject(AtomicInteger.class).get());
        }

**_You can omit `drools.` boilerplate by for extending [test](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/java/org/droolsassert/DroolsAssert2Test.java) class from the rule if you don't bother._**

Atomic long rule will be activated twice, `getObjects` method returns all instances of the class as a list, there were left 3 facts in total in the session for the following case.

        @Test
        @TestRules(expected = { "atomic int rule", "atomic long rule" })
        public void testLong() {
            drools.insert(new AtomicInteger(), new AtomicLong(), new AtomicLong());
            drools.fireAllRules();
            drools.assertFactsCount(3);
            assertEquals(2, drools.getObjects(AtomicLong.class).size());
        }

You can assert how many times the rule was activated and use method local `ignore` option. Wildcards could be used to ignore multiple rules matching a pattern, [more](https://github.com/droolsassert/droolsassert/wiki/Name-patterns)
    
        @Test
        @TestRules(expectedCount = { "2", "atomic long rule" }, ignore = "* int rule")
        public void testActivationCount() {
            drools.insertAndFire(new AtomicInteger(), new AtomicLong(), new AtomicLong());
            assertEquals(2, drools.getObjects(AtomicLong.class).size());
        }

No rules expected to be activated when we insert BigDecimal and object should have it's default zero value. 

        @Test
        @TestRules(expected = {})
        public void testNoRulesWereActivated() {
            drools.insertAndFire(new BigDecimal(0));
            drools.assertFactsCount(1);
            assertEquals(0, drools.getObject(BigDecimal.class).intValue());
        }
    }

**Example output**

	00:00:00 org.droolsassert.DroolsAssertTest#testLong
	00:00:00 --> inserted #749981943: AtomicInteger[value=0]
	00:00:00 --> inserted #567852222: AtomicLong[value=0]
	00:00:00 --> inserted #1541433310: AtomicLong[value=0]
	00:00:00 --> fireAllRules
	00:00:00 <-- 'before' activated by [AtomicInteger#749981943]
	before rules: 0
	00:00:00 <-- 'before' activated by [AtomicLong#567852222]
	before rules: 0
	00:00:00 <-- 'before' activated by [AtomicLong#1541433310]
	before rules: 0
	00:00:00 <-- 'atomic int rule' activated by [AtomicInteger#749981943]
	00:00:00 <-- 'atomic long rule' activated by [AtomicLong#567852222]
	00:00:00 <-- 'atomic long rule' activated by [AtomicLong#1541433310]
	00:00:00 <-- 'after' activated by [AtomicInteger#749981943]
	after rules: 1
	00:00:00 <-- 'after' activated by [AtomicLong#567852222]
	after rules: 1
	00:00:00 <-- 'after' activated by [AtomicLong#1541433310]
	after rules: 1

**Example failure**

    java.lang.AssertionError: expected: [some other rule] unexpected: [atomic int rule]
        at org.junit.Assert.fail(Assert.java:88)
        at org.droolsassert.DroolsAssert.assertActivations(DroolsAssert.java:156)
        at org.droolsassert.DroolsAssert.awaitForActivations(DroolsAssert.java:186)
        at org.droolsassert.DroolsAssert.awaitForActivations(DroolsAssert.java:176)
        at org.droolsassert.DroolsAssert.evaluate(DroolsAssert.java:316)
        at org.droolsassert.DroolsAssert$1.evaluate(DroolsAssert.java:298)
        at org.junit.rules.RunRules.evaluate(RunRules.java:20)
        ...
    
    java.lang.AssertionError: expected:<2> but was:<1>
        at org.junit.Assert.fail(Assert.java:88)
        at org.junit.Assert.failNotEquals(Assert.java:834)
        at org.junit.Assert.assertEquals(Assert.java:645)
        at org.junit.Assert.assertEquals(Assert.java:631)
        at org.droolsassert.DroolsAssertTest.testInt(DroolsAssertTest.java:26)
        ...
