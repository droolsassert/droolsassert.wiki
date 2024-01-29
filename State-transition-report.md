Generate state transition report to visualize the [rule logic](https://github.com/droolsassert/droolsassert/blob/master/droolsassert/src/test/resources/org/droolsassert/complexEventProcessing.drl).  

<p align="center" width="100%">
  <img src="https://github.com/droolsassert/droolsassert/blob/master/wiki-data/stateTransitionGraph.png" width="65%" />
</p>

Use `@DroolsSession#showStateTransitionPopup` property for interactive pop-up window while development and define system property for maven  

    -Ddroolsassert.stateTransitionReport[=<image_format>[<path_separator><directory_path>]]
 
image_format - graph output image format, default png  
 
directory_path - directory for reports per test, default  

    target/droolsassert/stateTransitionReport

Maven command line  

    mvn clean install -Ddroolsassert.stateTransitionReport
