This test suite is a standard XLT test suite. If you already know, how to work with XLT and test suites, you can skip this chapter.

1. See the [Requirements](Requirements).
2. Clone this test suite or download an archive.
3. Compile it with Maven or simply let your IDE do it (adjust the build path):
  * `mvn compile`

4. Tell your master controller about the test suite:
 * Open the file `<xlt>/config/mastercontroller.properties`.
 * Make sure that it contains the following line: 
   `com.xceptance.xlt.mastercontroller.testSuitePath = <full path this test suite>`

5. Configure the tests.
6. Run it.

Please see the [XLT User Manual](https://lab.xceptance.de/releases/xlt/latest/user-manual.html) for further instructions on how to work with test suites and configure load tests.