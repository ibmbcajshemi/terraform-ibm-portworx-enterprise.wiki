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

https://ibm.ent.box.com/file/1287989973590?s=8qz64r9ncbkr3q0or8b76znsonle73we



kubectl delete deployment -n <namespace> portworx-operator ??
uninstall operator ?




https://cloud.ibm.com/docs/openshift?topic=openshift-storage_portworx_removing