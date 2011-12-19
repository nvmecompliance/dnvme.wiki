## General

Please use the script checkpatch.pl in the scripts directory to check for coding standards. Also its a good practice to run the code changes by unit tests before submitting the patches.

## Unit Tests

1. Unit tests are present inside the dnvme repo under unittest directory.
2. Unit tests are created to check specific functionality of the dnvme IOCTL. Whenever a code change is done to dnvme its imperative to add unit tests to test.c (inside dnvme/uinttest) and do the verification before submitting the patches. Also all the existing unit test cases should be run against the change.
3. Unit tests basically comprise of case statements pertaining to single functionality of dnvme.

_Note:-Even though we are developing NVME Compliance Suite Test App, unit tests do help a lot in fixing on errors during development..so we highly recommend the unit test approach. Moreover it also help in parallel development of NVME Compliance Suite Test App, Dnvme driver and Qemu._

## Pull Requests

After all the above mentioned steps, you can go ahead and put a pull request for us to review and merge!