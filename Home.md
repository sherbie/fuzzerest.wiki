**TODO**

* Add data validation for input
    * constants
    * expectations
    * target model
    * validation happens immediately after a file is loaded
* Simplify configuration
    * Define default input parameters for all cli args in a model
    * Results dir should separate test results from others
* Multi-threaded requests
* Use jupyter notebook as a ui running from a docker container
* Genericize mutator to be an interface to any RNG tool
    * Create abstraction layer between radamsa and mutator
        * Wrap radamsa
        * Mutator interface communicates w/ wrapper
    * Use wrapper of python's internal random suite, e.g. [this one](https://stackoverflow.com/a/66018273)
    * Wrap fuzz-db
* Check if radamsa exists, if not, log a warning and use another fuzzing method
* Create abstraction layer between slack_client and fuzzer