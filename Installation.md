This test suite is a standard XLT test suite. If you already know how to work with XLT and test suites, you can skip this chapter.

* See the [[Requirements|Requirements]].

* Git clone this test suite or download an archive.

* Import all the files in _\<XLT\>/lib/_ as (external) jars.

* Compile it with Ant or simply let your IDE do it (adjust the build path):

  `$> cd $> ant compile`

* Tell your master controller about the test suite:

 * Open the file `<xlt>/config/mastercontroller.properties`.
 * Make sure that it contains the following line: 
   `com.xceptance.xlt.mastercontroller.testSuitePath = <full path this test suite>`

* Configure the tests.

* Run it.

Please see the [[XLT user manual| https://lab.xceptance.de/releases/xlt/latest/user-manual.html ]] for further instructions on how to work with test suites and configure load tests.