**Table of Contents**

1. [Performance Testing](#performance-testing)
1. [Testing Scenarios Matrix](#testing-scenario-matrix)


***


## Performance Testing
* 0.1.1 results
* 0.2.0 results


## Testing Scenario Matrix

|         Functionality         |        Scenario        |   Scenario Name   | Test |
|:-----------------------------:|:----------------------:|:-----------------:|:----:|
|                               |                        |                   |      |
|         **checkAcl()**        |                        |                   |      |
|                               |  Public ACL listing enabled |     checkAcl.1    |  [#47](https://github.com/sa7mon/issues/47)    |
|                               |      AccessDenied      |     checkAcl.2    |  test_checkAcl()|
|                               |    AllAccessDisabled   |     checkAcl.3    | test_checkAcl() |
|                               |  Bucket doesn't exist  |     checkAcl.4    | [#47](https://github.com/sa7mon/issues/47)     |
|      **checkAwsCreds()**      |                        |                   |      |
|                               |      Creds not set     |  checkAwsCreds.1  |   [#37](https://github.com/sa7mon/S3Scanner/issues/37)   |
|                               |        Creds set       |  checkAwsCreds.2  |   [#37](https://github.com/sa7mon/S3Scanner/issues/37)   |
|     **checkBucketName()**     |                        |                   |      |
|                               |      Under length      | checkBucketName.1 |test_checkBucketName()|
|                               |       Over length      | checkBucketName.2 |test_checkBucketName()|
|                               |  Forbidden characters  | checkBucketName.3 |test_checkBucketName()|
|                               |       Blank name       | checkBucketName.4 | [#48](https://github.com/sa7mon/S3Scanner/issues/48)     |
|                               |        Good name       | checkBucketName.5 | [#48](https://github.com/sa7mon/S3Scanner/issues/48)  |
| **checkBucketWithoutCreds()** |                        |                   |      |
|                               |   Non-existent bucket  |  checkBucketwc.1  | [#49](https://github.com/sa7mon/S3Scanner/issues/49)     |
|                               |       Good bucket      |  checkBucketwc.2  | [#49](https://github.com/sa7mon/S3Scanner/issues/49)|
|                               |   No public read perm  |  checkBucketwc.3  | [#49](https://github.com/sa7mon/S3Scanner/issues/49)     |
|        **dumpBucket()**       |                        |                   |      |
|                               |   public read enabled  |    dumpBucket.1   | test_dumpBucket() |
|                               |  public read disabled  |    dumpBucket.2   | [#50](https://github.com/sa7mon/S3Scanner/issues/50)|
|                               | auth'd users read enabled | dumpBucket.3 | [#50](https://github.com/sa7mon/S3Scanner/issues/50)|
|      **getBucketSize()**      |                        |                   |      |
|                               | too many files to list |  getBucketSize.1  |test_getBucketSizeTimeout()|
|                               |   public read enabled  |  getBucketSize.2  |test_getBucketSize()|
|                               |  public read disabled  |  getBucketSize.3  |[#51](https://github.com/sa7mon/S3Scanner/issues/51)      |
|                               | bucket doesn't exist   |  getBucketSize.4  |[#51](https://github.com/sa7mon/S3Scanner/issues/51)|
|        **listBucket()**       |                        |                   |      |
|                               |   public read enabled  |    listBucket.1   | test_listBucket() |
|                               |  public read disabled  |    listBucket.2   | [#52](https://github.com/sa7mon/S3Scanner/issues/52)|
|        **main args**          |                        |                   |      |
|                               | (none supplied)        | mainargs.1        | test_arguments()|
|                               | --out-file             | mainargs.2        | [#53](https://github.com/sa7mon/S3Scanner/issues/53)|
|                               | --list                 | mainargs.3        |[#53](https://github.com/sa7mon/S3Scanner/issues/53) |
|                               | --dump                 | mainargs.4        |[#53](https://github.com/sa7mon/S3Scanner/issues/53)|

