## General

Please use the script checkpatch.pl in the scripts directory to check patches before submitting. Also its good to run the code changes by Unit tests and FIO tests described below.

## Unit tests

* Unit tests are present inside the dnvme repo under unittest directory.
* The unit tests are created to check specific functionality of the dnvme IOCTL and its corresponding interface in Qemu. Whenever a code change is done either to dnvme or Qemu  its imperative to add unit tests to test.c (inside dnvme/uinttest) and do the verification before submitting the patches. Also all the existing unit test cases should be run against the change.
_Note:-Even though we are developing NVME Compliance Suite Test App, unit tests do help a lot in fixing on errors during development..so we highly recommend the unit test approach. Moreover it also help in parallel development of NVME Compliance Suite Test App, Dnvme driver and Qemu._
* Unit tests basically comprise of case statements pertaining to single functionality of dnvme.

## FIO tests

* After all the unit tests are run..we also run Qemu against NVME driver (production driver) using fio utility present in Ubuntu..It basically tests IO reads/writes of MB order.
