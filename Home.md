# Introduction
This repository contains all there is to know about the automated tests
The tests rely on the python nose framework and thus all testsuites, testfiles, testmodules, testclasses and testcases must be compliant to the definition nose relies on.
***

The integration tests can be installed like this:  
* Ubuntu: `apt-get install openvstorage-test`

# Structure
The topdirectories within this repo are CI and PACKAGING
* **Ci:**
    The ci directory contains all logic regarding the autotests itself, it consists out of 4 subdirectories: config, api_lib, scenario_helpers and scenarios  
    - **api_lib:** (Generic) libraries for setup and validation, which on their turn consist out of 3 subdirectories: backend (Ceph, Swift, ALBa, ...), framework (vDisk, vMachine, vPool,...), store (Arakoon, Memcache, Pyrakoon, ...)
    - **Config:** Configuration files used by the integration tests  
    - **Scripts:** Scripts used mainly to commit testresults to TestRail  
    - **Tests:** The testsuites itself  
* **Packaging:**
    The packaging directory contains logic to create the openvstorage-test package

```
Example structure of test libraries
ci
packaging

ci.api_lib
ci.config
ci.scenario_helpers
ci.scenarios

```

# Usage

`ipython`
`from ci.autotests import Autotests`

### Listing tests
`AutoTests.list_tests()`
`AutoTests.list_tests('ci.scenarios.arakoon)`

Example output of above command:  
```
In [1]: from ci.autotests import AutoTests

In [2]: AutoTests.list_tests()
Out[2]: 
['ci.scenarios.arakoon.ovs_4509_validate_arakoon_collapse_test',
 'ci.scenarios.arakoon.ar_0002_arakoon_cluster_validation_test',
 'ci.scenarios.arakoon.ovs_3671_validate_archiving_of_existing_arakoon_data_on_create_and_extend_test',
 'ci.scenarios.edge.reroute',
 'ci.scenarios.storagerouter.tdr_0001_add_append_remove_role_test',
 'ci.scenarios.healthcheck.healthcheck_run_test',
 'ci.scenarios.system.test_basic_logrotate',
 'ci.scenarios.hypervisor.automated_ha',
 'ci.scenarios.backend.be_0002_add_update_remove_preset_test',
 'ci.scenarios.backend.be_0001_add_and_remove_backend_test',
 'ci.scenarios.vmachine.check_scrubbing_test',
 'ci.scenarios.vmachine.perform_fio_test',
 'ci.scenarios.installation.services_check_test',
 'ci.scenarios.installation.ssh_check_test',
 'ci.scenarios.vPool.mds_regression',
 'ci.scenarios.vPool.add_remove_alba_vpool_test',
 'ci.scenarios.vDisk.offline_migrate_test',
 'ci.scenarios.vDisk.rapid_creation_same_device',
 'ci.scenarios.vDisk.regress_template_memleak_test',
 'ci.scenarios.vDisk.rollback_vdisk_test',
 'ci.scenarios.vDisk.deployment_vdisk_test',
 'ci.scenarios.vDisk.basic_dtl_vdisk_test',
 'ci.scenarios.vDisk.data_corruption_reg_test',
 'ci.scenarios.vDisk.validate_clone_disk_test',
 'ci.scenarios.vDisk.validate_template_disk_test',
 'ci.scenarios.vDisk.advanced_dtl_vdisk_test']
```

### Run tests
To run a test, simply copy/paste a testcase from above output and run it  

`Autotests.run('ci.scenarios.vDisk.advanced_dtl_vdisk_test')`

Its also possible to run entire testclasses, testmodules or testsuites by just copy/pasting up until the desired depth  
`AutoTests.run('ci.scenarios.installation')`
`AutoTests.run('ci.scenarios.healthcheck')`

# Implementing your own tests

To contribute your own autotests to this repo you have to follow the rules of conduct:
- Separate setup, validation and autotests through the default QA structure:
```
ci.tests
ci.lib.validation
ci.lib.setup

ci.lib.validation.store
ci.lib.validation.backend
ci.lib.validation.framework

ci.lib.setup.store
ci.lib.setup.backend
ci.lib.setup.framework
```

- When creating autotests, you add your test to `ci.tests`. *Because we are working with NOSE*, all autotest methods need to *end* with `_test()` and files need to end with `_test.py`

- When you contribute your autotest: 
  - Make a new branch
  - Adjust your autotest
  - Run tests (master and your own in parallel and check if everything succeeded ==> this is not to break the master branch and falsify the results.)
  - Validate by yourself
  - Create pull request 
  - Validate by 3rd party
  - Merge
  - Done!

- Make your tests as modular and independent as possible. (Don't depend on other autotests **only** on the libraries)

- Make your code as generic and flexible as possible (Tests need to *PASS* on hyper-scale and hyperconverged)

- Make it possible to work with external settings/configuration

# Nose basic guidelines
The tests rely on the python-nose framework  
Basic guidelines on how the tests should be defined and on the setup and teardown (http://nose.readthedocs.org/en/latest/writing_tests.html)

Layout/structure used by ovs:  
```
integrationtests
 \_ ci
     \_ scenarios
          \_ api
               \_ __init__.py
               \_ extended_test.py
          \_ arakoon
               \_ __init__.py
               \_ ovs_4509_validate_arakoon_collapse_test/__init__.py
               \_ ovs_4509_validate_arakoon_collapse_test/main.py
          \_ backend
               \_ __init__.py
               \_ be_0001_add_and_remove_backend_test/__init__.py
               \_ be_0001_add_and_remove_backend_test/main.py
          \_ ...
```  
The directories api, arakoon, backend and so on all contain an \_\_init\_\_.py file  
The same directories can contain several other files containing testcode  
If you want nose to detect tests, the tests must be defined within this directory tree: ci.tests.<testsuite> AND the test class, must start with Test, eg: TestArakoon  
All specific testcases, must then contain \_test, test\_, \_Test or Test\_ to be picked up by nose  

## Definitions

ci.tests.arakoon is considered a test package  
ci.tests.arakoon.extend_promote_demote_test is considered a test module  
ci.tests.arakoon.extend_promote_demote_test.TestArakoon is considered a test class  
ci.tests.arakoon.extend_promote_demote_test.TestArakoon.ar_0001_validate_create_extend_shrink_delete_cluster_test is considered a test case  

## Setup and teardown

### Explanation
Code in the setup can be used to deploy several things in order for the tests to be able to be executed  
Eg: The vDisk testcases require a vPool to be present, this vPool could be deployed and validated in the setup code of the vDisk testsuite  

Code in the teardown can be used to clean up several things that was deployed in the setup and/or during the several executed testcases  
Eg: The vDisk testcases required a vPool, so the teardown can clean this up again  

The point of all of this is to maintain a clean environment for each subsequent testsuite, so they can be executed entirely independent of eachother

### Options
Setup and teardown can be defined on several levels:

#### Package
To define setup and or teardown on package level, the setup and teardown must be defined in the \_\_init\_\_.py file inside the testsuite, eg: ci.tests.arakoon.\_\_init\_\_.py  
The setup can be named: setup, setup_package, setUp, or setUpPackage  
The teardown can be named: teardown, teardown_package, tearDown or tearDownPackage  

Eg: You have a structure like this:  
* ci.tests.arakoon.arakoon_1_test.py  
* ci.tests.arakoon.arakoon_2_test.py  

If autotests are executed like this:  
```
from ci import autotests
autotests.run('ci.tests.arakoon')
autotests.run('ci.tests.arakoon.arakoon_1_test')
autotests.run('ci.tests.arakoon.arakoon_2_test')
autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass1')
autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass2.test1')
```
In all of the above cases the setup will be executed as initial step (if present) and the teardown will be executed as very last step of code execution (if present)

#### Module
To define setup and or teardown on module level, the setup and teardown must be defined in the module inside the testsuite, eg: ci.tests.arakoon.arakoon_1_test.py  
The setup and teardown code must be defined within the module, but not within any class inside the module  
The setup can be named: setup, setup_module, setUp or setUpModule  
The teardown can be named: teardown, teardown_module, or tearDownModule  

Eg: You have a structure like this:  
* ci.tests.arakoon.arakoon_1_test.py  
* ci.tests.arakoon.arakoon_2_test.py  

If autotests are executed like this:  
```
from ci import autotests
autotests.run('ci.tests.arakoon')
autotests.run('ci.tests.arakoon.arakoon_1_test')
autotests.run('ci.tests.arakoon.arakoon_2_test')
autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass1')
autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass2.test1')
```
In all of the above cases the setup will be executed after the package setup has been executed (if present) and the teardown will be executed after the package teardown has been executed (if present)

#### Class
To define setup and or teardown on class level, the setup and teardown must be defined in the class inside the module inside the testsuite, eg: ci.tests.arakoon.arakoon_1_test.TestArakoon  
The setup can be named: setup_class, setupClass, setUpClass  
The teardown can be named: teardown_class, teardownClass, tearDownClass  

Eg: You have a structure like this:  
* ci.tests.arakoon.arakoon_1_test/main.py  
* ci.tests.arakoon.arakoon_2_test/main.py  

If autotests are executed like this:  
```
from ci.autotests import Autotests
Autotests.run('ci.tests.arakoon')
Autotests.run('ci.tests.arakoon.arakoon_1_test')
Autotests.run('ci.tests.arakoon.arakoon_2_test')
Autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass1')
Autotests.run('ci.tests.arakoon.arakoon_1_test.TestClass2.test1')
```
In all of the above cases the setup will be executed after the package and module setup have been executed (if present) AND BEFORE EVERY SEPARATE TESTCASE  
In all of the above cases the teardown will be executed after the package and module teardown have been executed (if present) AND AFTER EVERY SEPARATE TESTCASE  
