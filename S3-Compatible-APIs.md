## Tested APIs

| Service                                                                                               | Status | Notes | Endpoints |
|-------------------------------------------------------------------------------------------------------|:------:|-------|-----------|
| [CenturyLink (Lumen) Cloud Computing](http://www.ctl.io)                                                                 |  ✅    | `S3Scanner --endpoint-url https://useast.os.ctl.io scan --bucket my-bucket`
| [Digital Ocean Spaces](https://www.digitalocean.com/products/spaces/)                                                    | ✅  | `S3Scanner --endpoint-url https://sfo2.digitaloceanspaces.com scan --bucket my-bucket`
| [Dreamhost Objects](https://www.dreamhost.com/cloud/storage/) | ✅ | `S3Scanner --endpoint-url https://objects.dreamhost.com --endpoint-address-style vhost --insecure scan --bucket my-bucket`
| [Google Cloud Storage Buckets](https://cloud.google.com/storage/docs/request-endpoints#xml-api) | ✅ | `s3scanner --endpoint-url https://storage.googleapis.com scan --bucket my-bucket`
| [IBM Cloud Object Storage](https://cloud.ibm.com/docs/cloud-object-storage/api-reference?topic=cloud-object-storage-compatibility-api-bucket-operations) | ✅ | `S3Scanner --endpoint-url https://s3.us-east.cloud-object-storage.appdomain.cloud scan --bucket public`
| [Linode Object Storage](https://www.linode.com/products/object-storage/) | ✅ | `S3Scanner --endpoint-url https://eu-central-1.linodeobjects.com --endpoint-address-style vhost scan --bucket my-bucket`|
| [Scaleway Object Storage](https://www.scaleway.com/en/object-storage/) | ✅ | `S3Scanner --endpoint-url https://s3.nl-ams.scw.cloud scan --bucket my-bucket` | <ul><li>s3.nl-ams.scw.cloud</li><li>s3.pl-waw.scw.cloud</li><li>s3.fr-par.scw.cloud</li></ul>
| [Vultr](https://www.vultr.com/docs/vultr-object-storage) | ✅ | `S3Scanner --endpoint-url https://ewr1.vultrobjects.com scan --bucket my-bucket`
| [Wasabi S3-compatible Cloud Storage](https://wasabi.com/s3-compatible-cloud-storage/) | ✅ | `S3Scanner --endpoint-url http://s3.wasabisys.com/ --insecure scan --bucket my-bucket`
| [Alibaba Cloud Object Storage](https://intl.cloud.tencent.com/document/product/436/6224#sample) | ❌ | URL format is `<BucketName-APPID>.cos.accelerate.myqcloud.com`. Throws exception when trying to get ACL | 

## APIs To Test

| Service                                                                                                                  | Notes |
|--------------------------------------------------------------------------------------------------------------------------|-------|
| Apache CloudStack                                                                                                        |       |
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
| [HDS Sapphire Lake](https://www.hds.com/)                                                                                |       |
| [HGST ActiveScale](http://www.hgst.com/products/systems/activescale-system-content-platform.html)                        |       |
| [Huawei Cloud OBS (Object Storage Service)](http://www.hwclouds.com/product/obs.html)                                    |       |
| [Huawei UDS Massive Storage System](http://www.huawei.com/en/storage/massive-storage/fusionstorage)                      |       |
| [IBM Cloud Object Storage](https://www.ibm.com/cloud-computing/products/storage/object-storage/)                         |       |
| Minio                                                                                                                    |       |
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
| [Tencent Cloud Object Storage](https://intl.cloud.tencent.com/product/cos)                                               |       |
| [ThinkOn Canada S3 Cloud Storage](http://www.thinkon.com)                                                                |       |
| TrueNAS Core                                                                                                             |       |
| [vCloud® Air™](http://vcloud.vmware.com/)                                                                                |       |
| [XSKY Object Storage (XEOS and XEDP)](https://www.xsky.com/en/)                                                          |       |