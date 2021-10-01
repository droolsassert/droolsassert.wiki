**Performance statistic gathering example for [chrono.drl](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/chrono.drl)**

You can print performance statistic which is automatically gathered while test runs. Performance of `then block` execution is counted. It is imperative that your `when block` does not have heavy computation (if any at all) which would be bad design and restrain drools to [make optimizations](https://docs.jboss.org/drools/release/6.1.0.Final/drools-docs/html/DroolsLanguageReferenceChapter.html#d0e7250). If you need to do a heavy method call in `when block`, redesign it to be two-step rule with heavy computation in `then block`. 

    @DroolsSession("classpath:/org/droolsassert/chrono.drl")
    public class RulesChronoTest {
        
        @RegisterExtension
        public DroolsAssert drools = new DroolsAssert();
        
        @Test
        @TestRules(expected = { "sleep method", "more than 200" })
        public void testRulesChronoListener() {
            for (int i = 1; i <= 50; i++)
                drools.insertAndFire(randomFunction(i));
            drools.printPerformanceStatistic();
        }
        
        public int randomFunction(int i) {
            return new Random().nextInt(i) * 10;
        }
    }

**Output**  

    ...
    00:00:00 --> inserted: Integer[value=80]
    00:00:00 --> fireAllRules
    00:00:00 <-- 'sleep method' has been activated by the tuple [Integer]
    00:00:00 --> retracted: Integer[value=80]
    00:00:00 Performance Statistic, total activations 63:
    more than 200 - min: 209.83 avg: 274.37 max: 400.70 activations: 13
    sleep method - min: 0.30 avg: 121.58 max: 399.43 activations: 50

**Performance time chart.** Following was designed for real environments, not tests. You can get not only totals of aggregated statistic, but also track 'the trend' and monitor extremums which could reveal issues and areas for performance optimizations.  

    @DroolsSession("classpath:/org/droolsassert/chrono.drl")
    public class RulesChronoTest {
        
        @RegisterExtension
        public DroolsAssert drools = new DroolsAssert();

        @Test
        @TestRules(expected = { "sleep method", "more than 200" })
        public void testRulesChronoChartRecorder() {
            drools.setRulesChrono(new RulesChronoChartRecorder(5000).schedule());
            
            for (int i = 1; i <= 110; i++)
                drools.insertAndFire(randomFunction(i));
            drools.printPerformanceStatistic();
            
            RulesChronoChartRecorder rulesChrono = drools.getRulesChrono();
            TreeMap<String, TimeSeries> rulesMaxChart = rulesChrono.getRulesMaxChart();
            rulesChrono.getRulesAvgChart().entrySet()
                    .forEach(e -> ChartUtils.pngChart(format("charts/%s.png", e.getKey()), 1024, 500, e.getValue(), black, rulesMaxChart.get(e.getKey()), lightGray));
        }
    }

Deliver jfree charts at the end of the flow or expose via rest API etc.

**sleep method rule**
![sleep method](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/charts/sleep%20method.png)

    <dependency>
        <groupId>org.droolsassert</groupId>
        <artifactId>da-utils</artifactId>
    </dependency>
    <dependency>
        <groupId>org.jfree</groupId>
        <artifactId>jfreechart</artifactId>
    </dependency>
