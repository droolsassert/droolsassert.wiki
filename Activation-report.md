Generate activation report to check how many rules were actually triggered during test run.  
First line of the report shows percentage of activated rules.  
Other lines show absolute count of rules activation.

    75.00 
    1       	after
    1       	atomic int rule
    0       	atomic long rule
    1       	before
 

Define system property to enable activation reports  

    -Ddroolsassert.activationReport[=[<directory_path>][<path_separator>][<file_path>]]
 
directory_path - directory for reports per test, default  

    target/droolsassert/activationReports/
 
file_path - consolidated report file path, default  

    target/droolsassert/activationReport.txt

Maven command line  

    mvn clean install -DargLine="-Ddroolsassert.activationReport"
