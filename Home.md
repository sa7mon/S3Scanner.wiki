**Table of Contents**

1. [Performance Testing](#performance-testing)
1. [Testing Scenarios Matrix](#testing-scenario-matrix)


***


## Performance Testing
* 0.1.1 results
* 0.2.0 results


## Testing Scenario Matrix

|         Functionality         |        Scenario        |   Scenario Name   | Done |
|:-----------------------------:|:----------------------:|:-----------------:|:----:|
|                               |                        |                   |      |
|         **checkAcl()**        |                        |                   |      |
|                               |  ACL listing is denied |     checkAcl.1    |      |
|                               |      AccessDenied      |     checkAcl.2    |      |
|                               |    AllAccessDisabled   |     checkAcl.3    |      |
|                               |  Bucket doesn't exist  |     checkAcl.4    |      |
|      **checkAwsCreds()**      |                        |                   |      |
|                               |      Creds not set     |  checkAwsCreds.1  |      |
|                               |        Creds set       |  checkAwsCreds.2  |      |
|     **checkBucketName()**     |                        |                   |      |
|                               |      Under length      | checkBucketName.1 |      |
|                               |       Over length      | checkBucketName.2 |      |
|                               |  Forbidden characters  | checkBucketName.3 |      |
|                               |       Blank name       | checkBucketName.4 |      |
|                               |        Good name       | checkBucketName.5 |      |
| **checkBucketWithoutCreds()** |                        |                   |      |
|                               |   Non-existent bucket  |  checkBucketwc.1  |      |
|                               |       Good bucket      |  checkBucketwc.2  |      |
|                               |   No public read perm  |  checkBucketwc.3  |      |
|        **dumpBucket()**       |                        |                   |      |
|                               |   public read enabled  |    dumpBucket.1   |      |
|                               |  public read disabled  |    dumpBucket.2   |      |
|      **getBucketSize()**      |                        |                   |      |
|                               | too many files to list |  getBucketSize.1  |      |
|                               |   public read enabled  |  getBucketSize.2  |      |
|                               |  public read disabled  |  getBucketSize.3  |      |
|        **listBucket()**       |                        |                   |      |
|                               |   public read enabled  |    listBucket.1   |      |
|                               |  public read disabled  |    listBucket.2   |      |
|        **main args**          |                        |                   |      |
|                               | (none supplied)        | mainargs.1        |      |
|                               | --out-file             | mainargs.2        |      |
|                               | --list                 | mainargs.3        |      |
|                               | --dump                 | mainargs.4        |      |

