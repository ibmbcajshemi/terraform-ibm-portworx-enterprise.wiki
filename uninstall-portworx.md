uninstall portworx

https://docs.portworx.com/portworx-enterprise/operations/operate-kubernetes/uninstall/uninstall-operator


Uninstall Portworx and wipe all drives add this to spec
kubectl edit -n kube-system storagecluster <storagecluster-name>

```
apiVersion: core.libopenstorage.org/v1
kind: StorageCluster
metadata:
  name: portworx
  namespace: kube-system
spec:       
  deleteStrategy:
    type: UninstallAndWipe
```

https://ibm.box.com/s/8qz64r9ncbkr3q0or8b76znsonle73we



kubectl delete deployment -n <namespace> portworx-operator ??
uninstall operator ?


https://cloud.ibm.com/docs/openshift?topic=openshift-storage_portworx_removing#:~:text=sh%20./px_cleanup.sh-,Removing%20Portworx%20from%20your%20cluster,-To%20stop%20billing

[Removing Portworx from your cluster](https://cloud.ibm.com/docs/openshift?topic=openshift-storage_portworx_removing#:~:text=sh%20./px_cleanup.sh-,Removing%20Portworx%20from%20your%20cluster,-To%20stop%20billing)