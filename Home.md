**TODO**

* Simplify configuration
    * Define default input parameters for all cli args in a model
* Multi-threaded requests
* Use jupyter notebook as a ui running from a docker container
* Genericize mutator to be an interface to any RNG tool
    * Use wrapper of python's internal random suite, e.g. [this one](https://stackoverflow.com/a/66018273)
    * Wrap fuzz-db
    * Wrap type juggler
    * Interfaces should be able to communicate with each other, e.g. one iteration produces output using the type juggler and fuzz-db
* Create abstraction layer between slack_client and fuzzer