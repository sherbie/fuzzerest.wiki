**TODO**

* Remove request.send_request return object fields which are redundancies of requests response object
* Add a debug header which includes a username
* Add data validation for input
    * constants
    * expectations
    * target model
* Simplify configuration
    * Define default input parameters for all cli args in a model
* Multi-threaded requests
* Use jupyter notebook as a ui running from a docker container
* Genericize mutator to be an interface to any RNG tool
* Create abstraction layer between radamsa and mutator
    * Wrap radamsa
    * Mutator interface communicates w/ wrapper
* Check if radamsa exists, if not, log a warning and use another fuzzing method
* Create abstraction layer between slack_client and fuzzer