# Objectives 
This guidance will provide a big picture of what happens in the cluster when OVN-Kubernetes database is rebuilt

# Article reference 
https://access.redhat.com/articles/6963671

## Infrastructure detail

* Openshift Container Platform: 4.13
* Control nodes: 3
  * 4 vCPU
  * 16GB MEM
* Worker nodes: 3
  * 4 vCPU
  * 8GB MEM
* Installation: UPI
* Network plugin: OVN-Kubernetes
* Platform: none 

## Procedure 

    $ oc get clusterversion
    NAME      VERSION   AVAILABLE   PROGRESSING   SINCE   STATUS
    version   4.13.4    True        False         6d2h    Cluster version is 4.13.4 

    $ oc get kubeapiserver -o=jsonpath='{range .items[0].status.conditions[?(@.type=="NodeInstallerProgressing")]}{.reason}{"\n"}{.message} 
    {"\n"}'
    AllNodesAtLatestRevision
    3 nodes are at revision 16

        $ for NODE in $(oc get nodes -o name --no-headers); do echo "Debug pod on node $NODE" ; oc debug $NODE -- chroot /host /bin/bash -c 
        'echo hello' ; sleep 2; done
        Debug pod on node node/master-0.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
        Temporary namespace openshift-debug-8crxj is created for debugging node...
        Starting pod/master-0shrocp4upi413ovnlabupshiftrdu2redhatcom-debug ...
        To use host binaries, run `chroot /host`
        hello

        Removing debug pod ...
        Temporary namespace openshift-debug-8crxj was removed.
        Debug pod on node node/master-1.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
        Temporary namespace openshift-debug-b589x is created for debugging node...
        Starting pod/master-1shrocp4upi413ovnlabupshiftrdu2redhatcom-debug ...
        To use host binaries, run `chroot /host`
        hello


    $ for OVNMASTER in $(oc -n openshift-ovn-kubernetes get pods -l app=ovnkube-master -o custom-columns=NAME:.metadata.name --no-headers); \
    >    do echo "········································" ; \
    >    echo "· OVNKube Master: $OVNMASTER ·" ; \
    >    echo "········································" ; \
    >    echo 'North' `oc -n openshift-ovn-kubernetes rsh -Tc northd $OVNMASTER ovn-appctl -t /var/run/ovn/ovnnb_db.ctl cluster/status OVN_Northbound | grep Role` ; \
    >    echo 'South' `oc -n openshift-ovn-kubernetes rsh -Tc northd $OVNMASTER ovn-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/status OVN_Southbound | grep Role`; \
    >    echo "····················"; \
    >    done
    ········································
    · OVNKube Master: ovnkube-master-4s22t ·
    ········································
    North Role: leader
    2023-08-11T10:54:36Z|00001|unixctl|WARN|failed to connect to /var/run/ovn/ovnsb_db.ctl
    ovn-appctl: cannot connect to "/var/run/ovn/ovnsb_db.ctl" (No such file or directory)
    command terminated with exit code 1
    South
    ····················
    ········································
    · OVNKube Master: ovnkube-master-b8hd6 ·
    ········································
    North Role: follower
    2023-08-11T10:54:36Z|00001|unixctl|WARN|failed to connect to /var/run/ovn/ovnsb_db.ctl
    ovn-appctl: cannot connect to "/var/run/ovn/ovnsb_db.ctl" (No such file or directory)
    command terminated with exit code 1
    South
    ····················
    ········································
    · OVNKube Master: ovnkube-master-qrzgn ·
    ········································
    North Role: follower
    2023-08-11T10:54:37Z|00001|unixctl|WARN|failed to connect to /var/run/ovn/ovnsb_db.ctl
    ovn-appctl: cannot connect to "/var/run/ovn/ovnsb_db.ctl" (No such file or directory)
    command terminated with exit code 1
    South
    ····················

    [quickcluster@upi-0 ~]$ for OVNNODEMASTER in $(oc get nodes -l node-role.kubernetes.io/master= -o custom-columns=NAME:.metadata.name --no-headers); \
    >   do echo "Deleting OVN-Kube Node on master $OVNNODEMASTER" ; \
    >   oc -n openshift-ovn-kubernetes delete --wait=false $(oc -n openshift-ovn-kubernetes get pod -l app=ovnkube-node --field-selector spec.nodeName=$OVNNODEMASTER -o name) ; sleep 4; \
    >   done
    Deleting OVN-Kube Node on master master-0.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-tj52s" deleted
    Deleting OVN-Kube Node on master master-1.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-cbfxx" deleted
    Deleting OVN-Kube Node on master master-2.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-klh92" deleted

    $ for NODE in $(oc get nodes -l '!node-role.kubernetes.io/master' -o name --no-headers); \
    > do echo "Restarting OVS services on node $NODE" ; \
    > oc debug $NODE -- chroot /host /bin/bash -c 'systemctl restart ovs-vswitchd ovsdb-server' ; sleep 2; \
    > done
    Restarting OVS services on node node/worker-0.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    Starting pod/worker-0shrocp4upi413ovnlabupshiftrdu2redhatcom-debug ...
    To use host binaries, run `chroot /host`

    Removing debug pod ...
    Restarting OVS services on node node/worker-1.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    Starting pod/worker-1shrocp4upi413ovnlabupshiftrdu2redhatcom-debug ...
    To use host binaries, run `chroot /host`

    Removing debug pod ...
    Restarting OVS services on node node/worker-2.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    Starting pod/worker-2shrocp4upi413ovnlabupshiftrdu2redhatcom-debug ...
    To use host binaries, run `chroot /host`

    Removing debug pod ...


    $ for OVNKUBENODE in $(oc get nodes -l '!node-role.kubernetes.io/master' -o custom-columns=NAME:.metadata.name --no-headers); \
    >   do echo "Deleting OVN-Kube Node on node $OVNKUBENODE" ; \
    >   oc -n openshift-ovn-kubernetes delete --wait=false $(oc -n openshift-ovn-kubernetes get pod -l app=ovnkube-node --field-selector spec.nodeName=$OVNKUBENODE -o name) ; sleep 3; \
    >   done
    Deleting OVN-Kube Node on node worker-0.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-8ncff" deleted
    Deleting OVN-Kube Node on node worker-1.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-5fm88" deleted
    Deleting OVN-Kube Node on node worker-2.shrocp4upi413ovn.lab.upshift.rdu2.redhat.com
    pod "ovnkube-node-qnq5t" deleted

While running the procedure, a pod was testing the below curl command toward a external website

    sh-4.4$ while true; do curl --noproxy '*' -L -k -w "total: %{time_total}  response: %{response_code}\\n" -o /dev/null -s "https://www.redhat.com"; sleep 2; done

At the moment of `ovn-kube-node` pod present in the the same node of the pod, the requests started to fail: 

    total: 0.648400  response: 200
    total: 19.917855  response: 000
    total: 18.106559  response: 000
    total: 6.077471  response: 000
    total: 6.064198  response: 000
    total: 6.059709  response: 000
    total: 6.075881  response: 000
    total: 6.081018  response: 000
    total: 6.063818  response: 000
    total: 6.080998  response: 000
    total: 6.067788  response: 000
    total: 6.066827  response: 000
    total: 6.076495  response: 000
    total: 6.074594  response: 000
    total: 1.650986  response: 200

Considering that the command was being applied in each 2 seconds, we had an outage of almost 30 seconds. 


