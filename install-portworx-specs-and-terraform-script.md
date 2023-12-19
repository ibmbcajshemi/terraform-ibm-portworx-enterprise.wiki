[terraform.tfvars sample](https://github.com/ibmbcajshemi/terraform-ibm-portworx-enterprise/blob/main/examples/iks-with-cloud-drives/terraform.tfvars.sample)

```
iks_cluster_name = "roks-refresh-portworx-storage"
ibmcloud_api_key = "mXZ14dHromOJj31G3EUNRi0hpmI4SQ7CvRuEe9L****"
resource_group = "irt-sandbox"
px_cluster_name = "px-enterpx-refresh-cluster" #new px cluster name each attempt on same ocp cluster
#prometheus_url = "http://prometheus:9090"
region = "us-south"
pwx_plan = "px-enterprise"

portworx_service_name = "px-enterpx-cloud-refresh"
portworx_version = "3.0.0"
namespace = "kube-system"
cloud_drives_sizes = [1024,1024,1024]
num_cloud_drives = 3 # multiply num_cloud_drives by  cloud_drive_size to get TiB per node. e.g. 3*1024 =3TiB per node. e.g. 2*1024=2TiB per node.
max_storage_node_per_zone = 6 # total TiB will be TiB per node * max_storage_node_per_zone. 3TiB per node * 6 =18TiB
use_cloud_drives = true
storage_classes = ["ibmc-vpc-block-5iops-tier","ibmc-vpc-block-5iops-tier","ibmc-vpc-block-5iops-tier"]

```


`install using portworx enterprise from ibm cloud catalog`



https://ibm.box.com/s/8qyx9w06dg30qlmh7faw3pjmjqhcwfe8
