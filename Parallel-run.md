It is safe to parallelize test execution.

	<plugin>
	    <groupId>org.apache.maven.plugins</groupId>
	    <artifactId>maven-surefire-plugin</artifactId>
	    <configuration>
	        <parallel>classes</parallel>
	        <forkCount>0</forkCount>
	        <threadCount>10</threadCount>
	    </configuration>
	</plugin>

You may want to extend test rule and make [logging integration](https://confluence.jetbrains.com/display/TCD9/Build+Script+Interaction+with+TeamCity#BuildScriptInteractionwithTeamCity-MessageFlowId) with your CI to gather together logging for the same test though.
