**TODO**

* ~~Replace `.format()` usages with f-strings~~ done: https://github.com/sherbie/fuzzerest/pull/3
* Remove request.send_request return object fields which are redundancies of requests response object
* Add a debug header which includes a username
* Simplify configuration
    * Define default input parameters for all cli args in a model
* Multi-threaded requests
* Use jupyter notebook as a ui running from a docker container
* Genericize mutator to be an interface to any RNG tool
* Create abstraction layer between radamsa and mutator
    * Wrap radamsa
    * Mutator interface communicates w/ wrapper
* Check if radamsa exists, if not, log a warning and use another fuzzing method