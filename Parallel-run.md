It is safe to parallelize test execution.

Run tests in parallel threads of the same JVM:

	<plugin>
	    <groupId>org.apache.maven.plugins</groupId>
	    <artifactId>maven-surefire-plugin</artifactId>
	    <configuration>
	        <parallel>classes</parallel>
	        <threadCount>10</threadCount>
	    </configuration>
	</plugin>

Run tests in parallel in forked JVMs:

	<plugin>
	    <groupId>org.apache.maven.plugins</groupId>
	    <artifactId>maven-surefire-plugin</artifactId>
	    <configuration>
	        <parallel>classes</parallel>
	        <forkCount>5</forkCount>
	    </configuration>
	</plugin>

