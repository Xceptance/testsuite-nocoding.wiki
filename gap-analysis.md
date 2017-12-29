#Gap Analysis

With version 2.0.0 come many changes. For the most part, it is only the backend that has changed. The syntax stayed the same. The old version had some errors that needed fixing. Furthermore, the code wasn't transparent enough and needed quite some time to understand where something happened. Last but not least, certain parts were hard to exchange easily.

In the following sections, we will recount the features of the library and this testsuite. After that, we will describe the requirements for the new version. Finally, we will compare the new version with the old one.

## Features



## Requirements for the new version
* Keep old syntax
* Separate parsing from executing
* Be efficient
* Better adaptability, especially:
    * DOM Mode
    * Other parsing formats, i.e. CSV-files