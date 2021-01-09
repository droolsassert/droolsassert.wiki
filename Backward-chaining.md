Inspired by [An Example of Backward Chaining in Drools](https://www.baeldung.com/drools-backward-chaining)

	package org.droolsassert;
	
	import org.droolsassert.BackwardChainingTest.Fact;
	import org.droolsassert.BackwardChainingTest.Result;
	
	global Result result;
	
	query belongsTo(String x, String y)
	    Fact(x, y;)
	    or
	    (Fact(z, y;) and belongsTo(x, z;))
	end
	
	rule "Great Wall of China BELONGS TO Planet Earth"
	when
	    belongsTo("Great Wall of China", "Planet Earth";)
	then
	    result.setValue("Decision one taken: Great Wall of China BELONGS TO Planet Earth");
	end
	
	rule "print all facts"
	when
	    belongsTo(element, place;)
	then
	    result.addFact(element + " IS ELEMENT OF " + place);
	end

**test**

    @DroolsSession("**/backwardChaining.drl")
    public class BackwardChainingTest extends DroolsAssert {
        
        @Rule
        public DroolsAssert droolsAssert = this;
        private Result result;
        
        @Before
        public void before() {
            setGlobal("result", result = new Result());
        }
        
        @Test
        @TestRules(expected = { "Great Wall of China BELONGS TO Planet Earth", "print all facts" })
        public void testIt() {
            
            insert(new Fact("Asia", "Planet Earth"));
            insert(new Fact("China", "Asia"));
            insert(new Fact("Great Wall of China", "China"));
            fireAllRules();
            
            out.println(toYaml(result));
        }
        
        public static class Fact {
            @Position(0)
            private String element;
            @Position(1)
            private String place;
            
            public Fact(String element, String place) {
                this.element = element;
                this.place = place;
            }
            
            public String getElement() {
                return element;
            }
            
            public String getPlace() {
                return place;
            }
        }
        
        public class Result {
            private String value;
            private List<String> facts = new ArrayList<>();
            
            public void setValue(String value) {
                this.value = value;
            }
            
            public List<String> getFacts() {
                return facts;
            }
            
            public void addFact(String fact) {
                facts.add(fact);
            }
        }
    }

**output**

	00:00:00 org.droolsassert.BackwardChainingTest#testIt
	00:00:00 --> inserted #1713605602: BackwardChainingTest.Fact[element=Asia,place=Planet Earth]
	00:00:00 --> inserted #1816468636: BackwardChainingTest.Fact[element=China,place=Asia]
	00:00:00 --> inserted #834824701: BackwardChainingTest.Fact[element=Great Wall of China,place=China]
	00:00:00 --> fireAllRules
	00:00:00 <-- 'Great Wall of China BELONGS TO Planet Earth' activated by [Fact(#834824701), InitialFactImpl(#1263391254), Object[](#1009326765)]
	00:00:00 <-- 'print all facts' activated by [Fact(#834824701), InitialFactImpl(#1263391254), Object[](#1107404311)]
	00:00:00 <-- 'print all facts' activated by [Fact(#1713605602), InitialFactImpl(#1263391254), Object[](#779018428)]
	00:00:00 <-- 'print all facts' activated by [Fact(#1816468636), InitialFactImpl(#1263391254), Object[](#505968231)]
	00:00:00 <-- 'print all facts' activated by [Fact(#834824701), InitialFactImpl(#1263391254), Object[](#623131585)]
	00:00:00 <-- 'print all facts' activated by [Fact(#1816468636), InitialFactImpl(#1263391254), Object[](#2063786038)]
	00:00:00 <-- 'print all facts' activated by [Fact(#834824701), InitialFactImpl(#1263391254), Object[](#1554877309)]
	---
	value: "Decision one taken: Great Wall of China BELONGS TO Planet Earth"
	facts:
	- "Great Wall of China IS ELEMENT OF China"
	- "Asia IS ELEMENT OF Planet Earth"
	- "China IS ELEMENT OF Asia"
	- "Great Wall of China IS ELEMENT OF Planet Earth"
	- "China IS ELEMENT OF Planet Earth"
	- "Great Wall of China IS ELEMENT OF Asia"

