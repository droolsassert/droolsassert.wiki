**[Test](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/java/org/droolsassert/ComplexEventProcessingTest.java) for [complexEventProcessing.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/complexEventProcessing.drl)**

Here are requirements: when one person calls another they should be connected. Call starts. Any new calls would be awaiting in 'dialing' state until either running call drop, in this case new call would start at once, or await timeout reached and dialing drops. Running call has its own timeout.

First option is to model/test the behavior using time periods. Dialing should be automatically ended after 7 seconds, so after 5 seconds nothing should happen and after 10 seconds dialing event should be retracted.

    @DroolsSession("classpath:/org/droolsassert/complexEventProcessing.drl")
    public class ComplexEventProcessingTest {
    
        @Rule
        public DroolsAssert drools = new DroolsAssert();
    
        @Before
        public void before() {
            drools.setGlobal("stdout", System.out);
        }
    
        @Test
        @TestRules(expected = {
                "input call",
                "drop dial-up if callee is talking",
                "drop the call if caller is talking more than permitted time",
                "call in progress dropped",
                "input call dropped"
        })
        public void testCallsConnectAndDisconnectLogic() {
            Dialing caller1Dial = new Dialing("11111", "22222");
            drools.insertAndFire(caller1Dial);
            drools.assertRetracted(caller1Dial);
            CallInProgress call = drools.getObject(CallInProgress.class);
            assertEquals("11111", call.callerNumber);
            
            drools.advanceTime(5, MINUTES);
            Dialing caller3Dial = new Dialing("33333", "22222");
            drools.insertAndFire(caller3Dial);
            drools.assertExist(caller3Dial);
            
            drools.advanceTime(5, SECONDS);
            drools.assertExist(call, caller3Dial);
            
            drools.advanceTime(5, SECONDS);
            drools.assertExist(call);
            drools.assertRetracted(caller3Dial);
            
            drools.advanceTime(1, HOURS);
            drools.assertRetracted(call);
            
            drools.assertAllRetracted();
        }

**_You can omit `drools.` boilerplate by for extending [test](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/java/org/droolsassert/ComplexEventProcessingTest2.java) class from the rule if you don't bother._**

Second option is to stick to events. We can wait for the very rule to be triggered and check whether the state of the session is expected after that. Then we are waiting for another scheduled activation to be triggered and check the state and so on. Test would fail in case expected rule is not triggered or the state fails the assertion. This way you free your test code from constants which are always subject to be changed and imply support efforts.
        
        @Test
        @TestRules(expected = {
                "input call",
                "drop dial-up if callee is talking",
                "drop the call if caller is talking more than permitted time",
                "call in progress dropped",
                "input call dropped"
        })
        public void testCallsConnectAndDisconnectLogicStickToEvents() {
            Dialing caller1Dial = new Dialing("11111", "22222");
            drools.insertAndFire(caller1Dial);
            drools.assertActivated("input call");
            drools.assertRetracted(caller1Dial);
            CallInProgress call = drools.getObject(CallInProgress.class);
            assertEquals("11111", call.callerNumber);
            
            Dialing caller3Dial = new Dialing("33333", "22222");
            drools.insertAndFire(caller3Dial);
            drools.assertActivated();
            drools.assertExist(call, caller3Dial);
            
            drools.awaitFor("drop dial-up if callee is talking");
            drools.assertActivated("drop dial-up if callee is talking", "input call dropped");
            drools.assertExist(call);
            drools.assertRetracted(caller3Dial);
            
            drools.awaitFor("drop the call if caller is talking more than permitted time");
            drools.assertActivatedCount(
                    1, "drop the call if caller is talking more than permitted time",
                    1, "call in progress dropped");
            drools.assertRetracted(call);
            
            drools.assertNoScheduledActivations();
            drools.assertAllRetracted();
        }

Domain classes being used
    
        public static class Dialing {
            public String callerNumber;
            public String calleeNumber;
    
            public Dialing(String callerNumber, String calleeNumber) {
                this.callerNumber = callerNumber;
                this.calleeNumber = calleeNumber;
            }
        }
    
        public static class CallInProgress {
            public String callerNumber;
            public String calleeNumber;
    
            public CallInProgress(String callerNumber, String calleeNumber) {
                this.callerNumber = callerNumber;
                this.calleeNumber = calleeNumber;
            }
        }
    
        public static class CallDropped {
            public String number;
            public String reason;
    
            public CallDropped(String number, String reason) {
                this.number = number;
                this.reason = reason;
            }
        }
    }

**Output**

    00:00:00 --> inserted: ComplexEventProcessingTest.Dialing[callerNumber=11111,calleeNumber=22222]
    00:00:00 --> fireAllRules
    00:00:00 <-- 'input call' has been activated by the tuple [Dialing]
    00:00:00 --> inserted: ComplexEventProcessingTest.CallInProgress[callerNumber=11111,calleeNumber=22222]
    00:00:00 --> retracted: ComplexEventProcessingTest.Dialing[callerNumber=11111,calleeNumber=22222]
    00:05:00 --> inserted: ComplexEventProcessingTest.Dialing[callerNumber=33333,calleeNumber=22222]
    00:05:00 --> fireAllRules
    00:05:08 <-- 'drop dial-up if callee is talking' has been activated by the tuple [Dialing, CallInProgress]
    00:05:08 --> inserted: ComplexEventProcessingTest.CallDropped[number=33333,reason=callee is busy]
    00:05:08 <-- 'input call dropped' has been activated by the tuple [CallDropped, Dialing]
    Dial-up 33333 dropped due to callee is busy
    00:05:08 --> retracted: ComplexEventProcessingTest.Dialing[callerNumber=33333,calleeNumber=22222]
    00:30:00 <-- 'drop the call if caller is talking more than permitted time' has been activated by the tuple [CallInProgress]
    00:30:00 --> inserted: ComplexEventProcessingTest.CallDropped[number=11111,reason=call timed out]
    00:30:00 <-- 'call in progress dropped' has been activated by the tuple [CallDropped, CallInProgress]
    Call 11111 dropped due to call timed out
    00:30:00 --> retracted: ComplexEventProcessingTest.CallInProgress[callerNumber=11111,calleeNumber=22222]

**Few more tests to mind**
    
    @Test
    @TestRules(expected = "input call")
    public void testAssertActivations() {
        drools.insertAndFire(new Dialing("11111", "22222"));
    }
    
    @Test
    @TestRules(expected = {
            "input call",
            "drop the call if caller is talking more than permitted time",
            "call in progress dropped"
    }, checkScheduled = true)
    public void testAssertScheduledActivations() {
        drools.insertAndFire(new Dialing("11111", "22222"));
    }
    
    @Test
    @TestRules(expected = {
            "input call",
            "drop the call if caller is talking more than permitted time",
            "call in progress dropped"
    })
    public void testAwaitForScheduledActivations() {
        Dialing caller1Dial = new Dialing("11111", "22222");
        drools.insertAndFire(caller1Dial);
        drools.assertRetracted(caller1Dial);
        CallInProgress call = drools.getObject(CallInProgress.class);
        assertEquals("11111", call.callerNumber);
        
        drools.awaitFor("drop the call if caller is talking more than permitted time");
        drools.assertNoScheduledActivations();
        drools.assertAllRetracted();
        
        Dialing caller3Dial = new Dialing("33333", "22222");
        drools.insertAndFire(caller3Dial);
        drools.assertRetracted(caller3Dial);
        call = drools.getObject(CallInProgress.class);
        assertEquals("33333", call.callerNumber);
        
        drools.assertFactsCount(1);
        drools.printFacts();
    }

**Regular heartbeat test for [temporalReasoning.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/temporalReasoning.drl)**

When heartbeats come regularly, no activations are expected.

    @DroolsSession("classpath:/org/droolsassert/temporalReasoning.drl")
    public class TemporalReasoningTest {
        
        @Rule
        public DroolsAssert drools = new DroolsAssert();
        
        @Before
        public void before() {
            drools.setGlobal("stdout", System.out);
        }
        
        @Test
        @TestRules(expected = {})
        public void testRegularHeartbeat() {
            Heartbeat heartbeat1 = new Heartbeat(1);
            drools.insertAndFireAt("MonitoringStream", heartbeat1);
            drools.advanceTime(5, SECONDS);
            drools.assertExist(heartbeat1);
            
            Heartbeat heartbeat2 = new Heartbeat(2);
            drools.insertAndFireAt("MonitoringStream", heartbeat2);
            drools.assertExist(heartbeat1, heartbeat2);
            drools.advanceTime(5, SECONDS);
            drools.assertRetracted(heartbeat1);
            drools.assertExist(heartbeat2);
            
            Heartbeat heartbeat3 = new Heartbeat(3);
            drools.insertAndFireAt("MonitoringStream", heartbeat3);
            drools.assertExist(heartbeat2, heartbeat3);
            drools.advanceTime(5, SECONDS);
            drools.assertRetracted(heartbeat2);
            drools.assertExist(heartbeat3);
            
            Heartbeat heartbeat4 = new Heartbeat(4);
            drools.insertAndFireAt("MonitoringStream", heartbeat4);
            drools.assertExist(heartbeat3, heartbeat4);
            drools.advanceTime(5, SECONDS);
            drools.assertRetracted(heartbeat3);
            drools.assertExist(heartbeat4);
            
            drools.assertFactsCount(1);
            assertEquals(4, drools.getObject(Heartbeat.class).ordinal);
            drools.printFacts();
        }
        
        public static class Heartbeat {
            public int ordinal;
            
            public Heartbeat(int ordinal) {
                this.ordinal = ordinal;
            }
        }
    }

**Output**

    00:00:00 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=1]
    00:00:00 --> fireAllRules
    00:00:05 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=2]
    00:00:05 --> fireAllRules
    00:00:10 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=3]
    00:00:10 --> fireAllRules
    00:00:15 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=4]
    00:00:15 --> fireAllRules
    00:00:20 Facts (1):
    TemporalReasoningTest.Heartbeat[ordinal=4]

**Irregular heartbeat test for [temporalReasoning.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/temporalReasoning.drl)**

When we observe gaps in heartbeat arrival then rule should be activated.

    @DroolsSession("classpath:/org/droolsassert/temporalReasoning.drl")
    public class TemporalReasoningTest {
        
        @Rule
        public DroolsAssert drools = new DroolsAssert();
        
        @Before
        public void before() {
            drools.setGlobal("stdout", System.out);
        }
        
        @Test
        @TestRules(expectedCount = { "1", "Sound the Alarm" })
        public void testIrregularHeartbeat() {
            drools.insertAndFireAt("MonitoringStream", new Heartbeat(1));
            drools.advanceTime(5, SECONDS);
            drools.advanceTime(5, SECONDS);
            drools.insertAndFireAt("MonitoringStream", new Heartbeat(2), new Heartbeat(3));
            drools.advanceTime(5, SECONDS);
            
            drools.assertFactsCount(2);
            drools.printFacts();
        }
    }

**Output**

    00:00:00 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=1]
    00:00:00 --> fireAllRules
    00:00:10 <-- 'Sound the Alarm' has been activated by the tuple [Heartbeat]
    No heartbeat
    00:00:10 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=2]
    00:00:10 --> fireAllRules
    00:00:10 --> inserted: TemporalReasoningTest.Heartbeat[ordinal=3]
    00:00:10 --> fireAllRules
    00:00:15 Facts (2):
    TemporalReasoningTest.Heartbeat[ordinal=2]
    TemporalReasoningTest.Heartbeat[ordinal=3]

**Test for [slidingTimeWindow.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/slidingTimeWindow.drl)**

    @DroolsSession("classpath:/org/droolsassert/slidingTimeWindow.drl")
    public class SlidingWindowTest {
        
        @Rule
        public DroolsAssert drools = new DroolsAssert();
        
        @Before
        public void before() {
            drools.setGlobal("stdout", System.out);
        }
        
        @Test
        @TestRules(expectedCount = { "5", "Sound the alarm if temperature rises above threshold" })
        public void testSlidingTimeWindow() {
            drools.insert(new TemperatureThreshold(2));
            
            for (int i = 0; i < 6; i++) {
                drools.insertAndFire(new SensorReading(i));
                drools.advanceTime(1, SECONDS);
            }
            
            drools.assertFactsCount(3);
            drools.printFacts();
        }
        
        public static class SensorReading {
            public double temperature;
            
            public SensorReading(double temperature) {
                this.temperature = temperature;
            }
            
            public double getTemperature() {
                return temperature;
            }
        }
        
        public static class TemperatureThreshold {
            public double max;
            
            public TemperatureThreshold(double max) {
                this.max = max;
            }
            
            public double getMax() {
                return max;
            }
        }
    }

**Output**

    00:00:00 --> inserted: SlidingWindowTest.TemperatureThreshold[max=2.0]
    00:00:00 --> inserted: SlidingWindowTest.SensorReading[temperature=0.0]
    00:00:00 --> fireAllRules
    00:00:01 --> inserted: SlidingWindowTest.SensorReading[temperature=1.0]
    00:00:01 --> fireAllRules
    00:00:02 --> inserted: SlidingWindowTest.SensorReading[temperature=2.0]
    00:00:02 --> fireAllRules
    00:00:03 --> inserted: SlidingWindowTest.SensorReading[temperature=3.0]
    00:00:03 --> fireAllRules
    00:00:04 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:04 --> inserted: SlidingWindowTest.SensorReading[temperature=4.0]
    00:00:04 --> fireAllRules
    00:00:04 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:05 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:05 --> inserted: SlidingWindowTest.SensorReading[temperature=5.0]
    00:00:05 --> fireAllRules
    00:00:05 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:06 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:06 Facts (3):
    SlidingWindowTest.TemperatureThreshold[max=2.0]
    SlidingWindowTest.SensorReading[temperature=4.0]
    SlidingWindowTest.SensorReading[temperature=5.0]

**Test for [slidingLengthWindow.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/slidingLengthWindow.drl)**

    @DroolsSession("classpath:/org/droolsassert/slidingLengthWindow.drl")
    public class SlidingWindowTest2 {
        
        @Rule
        public DroolsAssert drools = new DroolsAssert();
        
        @Before
        public void before() {
            drools.setGlobal("stdout", System.out);
        }
        
        @Test
        @TestRules(expectedCount = { "2", "Sound the alarm if temperature rises above threshold" })
        public void testSlidingLengthWindow() {
            drools.insert(new TemperatureThreshold(2));
            
            for (int i = 0; i < 6; i++) {
                drools.insertAndFire(new SensorReading(i));
                drools.advanceTime(1, SECONDS);
            }
            
            drools.assertFactsCount(7);
            drools.printFacts();
        }
    }

**Output**

    00:00:00 --> inserted: SlidingWindowTest.TemperatureThreshold[max=2.0]
    00:00:00 --> inserted: SlidingWindowTest.SensorReading[temperature=0.0]
    00:00:00 --> fireAllRules
    00:00:01 --> inserted: SlidingWindowTest.SensorReading[temperature=1.0]
    00:00:01 --> fireAllRules
    00:00:02 --> inserted: SlidingWindowTest.SensorReading[temperature=2.0]
    00:00:02 --> fireAllRules
    00:00:03 --> inserted: SlidingWindowTest.SensorReading[temperature=3.0]
    00:00:03 --> fireAllRules
    00:00:04 --> inserted: SlidingWindowTest.SensorReading[temperature=4.0]
    00:00:04 --> fireAllRules
    00:00:04 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:05 --> inserted: SlidingWindowTest.SensorReading[temperature=5.0]
    00:00:05 --> fireAllRules
    00:00:05 <-- 'Sound the alarm if temperature rises above threshold' has been activated by the tuple [TemperatureThreshold, Double]
    Temperature Rises Above Threshold
    00:00:06 Facts (7):
    SlidingWindowTest.TemperatureThreshold[max=2.0]
    SlidingWindowTest.SensorReading[temperature=0.0]
    SlidingWindowTest.SensorReading[temperature=1.0]
    SlidingWindowTest.SensorReading[temperature=2.0]
    SlidingWindowTest.SensorReading[temperature=3.0]
    SlidingWindowTest.SensorReading[temperature=4.0]
    SlidingWindowTest.SensorReading[temperature=5.0]

**_[Theory on RedHat site](https://access.redhat.com/documentation/en-us/red_hat_decision_manager/7.4/html/decision_engine_in_red_hat_decision_manager/cep-con_decision-engine)_**

[![Analytics](https://ga-beacon.appspot.com/UA-160010393-1/droolsassert/wiki/2.-Complex-event-processing?pixel)](https://github.com/igrigorik/ga-beacon)