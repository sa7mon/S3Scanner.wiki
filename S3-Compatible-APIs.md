## Tested APIs

| Service                                                                                                                                                  | Status | Insecure | Address Style | Endpoints                                                   | Notes                                                                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|--------|----------|---------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------|
| [Alibaba Cloud Object Storage](https://www.alibabacloud.com/product/oss) | ✅ | No | path | https://oss.aliyuncs.com<br /> [All endpoints](https://www.alibabacloud.com/help/doc-detail/31837.htm?spm=a2c63.l28256.a3.36.791c51391Orp8r) |
| [CenturyLink (Lumen) Cloud Computing](http://www.ctl.io)                                                                                                 | ✅      | No       | path          | https://useast.os.ctl.io                                    |                                                                                        |
| [Digital Ocean Spaces](https://www.digitalocean.com/products/spaces/)                                                                                    | ✅      | No       | path          | https://sfo2.digitaloceanspaces.com                         |                                                                                        |
| [Dreamhost Objects](https://www.dreamhost.com/cloud/storage/)                                                                                            | ✅      | Yes      | vhost         | https://objects.dreamhost.com                               |                                                                                        |
| [Google Cloud Storage Buckets](https://cloud.google.com/storage/docs/request-endpoints#xml-api)                                                          | ✅      | No       | path OR vhost         | https://storage.googleapis.com                              |                                                                                        |
| [IBM Cloud Object Storage](https://cloud.ibm.com/docs/cloud-object-storage/api-reference?topic=cloud-object-storage-compatibility-api-bucket-operations) | ✅      | No       | path          | https://s3.us-east.cloud-object-storage.appdomain.cloud     |                                                                                        |
| [Linode Object Storage](https://www.linode.com/products/object-storage/)                                                                                 | ✅      | No       | vhost         | https://eu-central-1.linodeobjects.com                      |                                                                                        |
| [Scaleway Object Storage](https://www.scaleway.com/en/object-storage/)                                                                                   | ✅      | No       | path          | s3.nl-ams.scw.cloud s3.pl-waw.scw.cloud s3.fr-par.scw.cloud |                                                                                        |
| [Tencent Cloud Object Storage](https://intl.cloud.tencent.com/document/product/436/6224#sample)                                                          | ✅      | No       | path          | <ul><li>https://cos.ap-guangzhou.myqcloud.com</li><li>https://cos.accelerate.myqcloud.com</li><li><a href="https://intl.cloud.tencent.com/document/product/436/6224">All Endpoints</a></li></ul> | S3Scanner should be given the bucket name in the form `bucket-APPID`. More info [here](https://intl.cloud.tencent.com/document/product/436/6224#examples) |
| [Vultr](https://www.vultr.com/docs/vultr-object-storage)                                                                                                 | ✅      | No       | path          | https://ewr1.vultrobjects.com                               |                                                                                        |
| [Wasabi S3-compatible Cloud Storage](https://wasabi.com/s3-compatible-cloud-storage/)                                                                    | ✅      | Yes      | path          | http://s3.wasabisys.com                                     |                                                                                        |

## APIs To Test

Connector to test with: https://github.com/gaul/s3proxy

| Service                                                                                                                  | Notes |
|--------------------------------------------------------------------------------------------------------------------------|-------|
| Apache CloudStack                                                                                                        |       |
| [Apache Hadoop Ozone](https://hadoop.apache.org/ozone/docs/0.3.0-alpha/s3.html)                                          |       | 
| Backblaze B2                                                                                                             |       |
| [Basho Technologies Riak CS](http://basho.com/riak-cloud-storage/)                                                       |       |
| [BriteSky Cloud Storage](http://www.britesky.ca/managed-cloud-services/off-site-cloud-backup/)                           |       |
| Ceph with RADOS gateway                                                                                                  |       |
| Cloudflare R2                                                                               | Not yet available as of 2021-10-18 |
| [Cloudian](http://www.cloudian.com/colt-cloud-storage-service-en.htm)                                                    |       |
| Cloudian HyperStore                                                                                                      |       |
| Connectria's Cloud Storage                                                                                               |       |
| [Cynny Space](http://www.cynnyspace.com)                                                                                 |       |
| [DCP (Distributed Cloud Platform)](https://www.gig.tech/evault-long-term-storage-service-lts2)                           |       |
| DDN Web Object Scaler (WOS) for on-premise cloud storage                                                                 |       |
| [EMC ECS](http://www.emc.com/storage/ecs/index.htm)                                                                      |       |
| Eucalyptus                                                                                                               |       |
| [FlexVault: Cloud Object Storage](https://www.flexvault.de/eternus-cd/)                                                  |       |
| [Garage](https://news.ycombinator.com/item?id=30256753) | |
| [HDS Sapphire Lake](https://www.hds.com/)                                                                                |       |
| [HGST ActiveScale](http://www.hgst.com/products/systems/activescale-system-content-platform.html)                        |       |
| [Huawei Cloud OBS (Object Storage Service)](http://www.hwclouds.com/product/obs.html)                                    |       |
| [Huawei UDS Massive Storage System](http://www.huawei.com/en/storage/massive-storage/fusionstorage)                      |       |
| [IBM Cloud Object Storage](https://www.ibm.com/cloud-computing/products/storage/object-storage/)                         |       |
| Minio                                                                                                                    | Might use [certificates](https://blog.min.io/certificate-based-authentication-with-s3/)       |
| [NEC Cloud IaaS](http://jpn.nec.com/cloud/service/platform_service/iaas.html)                                            |       |
| NetApp StorageGRID                                                                                                       |       |
| [NetApp® StorageGRID® Webscale](http://www.netapp.com/us/)                                                               |       |
| [NIFTY Cloud Object Storage](http://cloud.nifty.com/service/obj_storage.htm)                                             |       |
| [NooBaa](https://www.noobaa.com)                                                                                         |       |
| OpenIO                                                                                                                   |       |
| Openstack Swift                                                                                                          |       |
| Oracle Cloud                                                                                                             |       |
| OwnCloud                                                                                                                 |Find a hosted instance for testing      |
| [Peak 10 Object Storage](http://www.peak10.com/products-services/cloud-services/object-storage/)                         |       |
| [Pure Storage – FlashBlade](https://www.purestorage.com/products/flashblade.html)                                        |       |
| [Pure Storage – ObjectEngine](https://www.purestorage.com/products/objectengine.html)                                    |       |
| [QingStor](https://www.qingcloud.com/index.aspx)                                                                         |       |
| [Red Hat Ceph Storage](https://www.redhat.com/en/technologies/storage/ceph)                                              |       |
| [Revera Vault](http://www.revera.co.nz/solutions/homeland-cloud-iaas/vault-quick-viewsuse-enterprise-storage/)           |       |
| Riak CS                                                                                                                  |       |
| RSTOR Space                                                                                                              |       |
| [Scality RING](http://www.scality.com/suse-enterprise-storage/)                                                          |       |
| [Storj DCS Object Storage](https://docs.storj.io/dcs/getting-started/gateway-mt)                                         | May require credentials to scan |
| [SwiftStack](https://www.swiftstack.com/solutions/backup-and-recovery)                                                   |       |
| [ThinkOn Canada S3 Cloud Storage](http://www.thinkon.com)                                                                |       |
| TrueNAS Core                                                                                                             |       |
| [vCloud® Air™](http://vcloud.vmware.com/)                                                                                |       |
| [XSKY Object Storage (XEOS and XEDP)](https://www.xsky.com/en/)                                                          |       |