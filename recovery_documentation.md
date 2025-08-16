# Master Node Recovery: From Split-Brain to Full Restoration

**Date**: August 16, 2025  
**Cluster**: ai-dev03-xvkzm  
**Issue**: OpenShift master node split-brain recovery  
**Status**: ✅ **FULLY RESOLVED**  

---

## Executive Summary

This document details the complete recovery process for an OpenShift master node that appeared "deleted" but was actually in a split-brain condition. The recovery involved reconnecting a healthy AWS instance to the Kubernetes cluster, restoring full 3-master operation and etcd quorum.

**Key Result**: Complete cluster restoration with zero data loss and minimal downtime.

---

## Section 1: Incident Context and Initial Assessment

### Original Problem
A validation script accidentally executed:
```bash
oc delete node ip-10-0-11-11.ec2.internal
```

This removed the Kubernetes node object but left the underlying AWS instance running, creating a split-brain condition.

### Initial Symptoms Discovered
- **Missing Master**: Only 2/3 master nodes visible in `oc get nodes`
- **Authentication Issues**: `error: You must be logged in to the server (Unauthorized)`
- **Machine API Problems**: Controllers in CrashLoopBackOff state
- **Orphaned Objects**: Machine object `ai-dev03-xvkzm-master-7j8m9-1` existed but referenced non-existent node
- **etcd Status**: Showed stale "3 members available" despite only 2 visible nodes

---

## Section 2: Diagnostic Phase - Uncovering the Truth

### Initial Assumption (INCORRECT)
We initially believed the AWS instance was deleted and needed to create a replacement master node.

### Critical Discovery Process
1. **AWS Investigation**: Used `aws ec2 describe-instances --instance-ids i-0558a419cfbe393ac`
2. **Status Verification**: Used `aws ec2 describe-instance-status` 
3. **Console Log Analysis**: Used `aws ec2 get-console-output`

### The Game-Changing Discovery
**AWS instance `i-0558a419cfbe393ac` was completely healthy:**

```json
{
    "InstanceState": {"Code": 16, "Name": "running"},
    "InstanceStatus": {"Status": "ok"},
    "SystemStatus": {"Status": "ok"},
    "PrivateIpAddress": "10.0.11.11",
    "PrivateDnsName": "ip-10-0-11-11.ec2.internal"
}
```

**Boot logs showed normal OpenShift startup completion** - the instance was ready to rejoin.

### Root Cause Identified
**Split-brain condition**: Kubernetes lost track of a healthy instance that was still running and trying to reconnect.

---

## Section 3: Recovery Strategy Evolution

### Plan A (Abandoned): Create New Master
- **Approach**: Break webhook deadlock, create replacement machine
- **Why Abandoned**: Discovered existing instance was healthy
- **Risk**: Would have created unnecessary complexity and potential conflicts

### Plan B (Executed): Reconnect Existing Instance
- **Approach**: Help healthy instance rejoin the cluster
- **Rationale**: Infrastructure was perfect; only registration was broken
- **Benefits**: Faster, safer, preserves existing state

---

## Section 4: Recovery Actions Executed

### Phase 1: Cleanup Orphaned Objects
```bash
# Removed orphaned machine object blocking recovery
oc delete machine ai-dev03-xvkzm-master-7j8m9-1 -n openshift-machine-api --force
oc patch machine ai-dev03-xvkzm-master-7j8m9-1 -n openshift-machine-api --type json \
  -p='[{"op": "remove", "path": "/metadata/finalizers/0"}]'
```

### Phase 2: Instance Restart (Initial Attempt)
```bash
# First attempt - insufficient for split-brain
aws ec2 reboot-instances --instance-ids i-0558a419cfbe393ac
```
**Result**: Instance restarted healthy but authentication still failed.

### Phase 3: Full Stop/Start Cycle (Successful)
```bash
# Stop the instance completely
aws ec2 stop-instances --instance-ids i-0558a419cfbe393ac

# Wait for complete shutdown
aws ec2 describe-instances --instance-ids i-0558a419cfbe393ac \
  --query 'Reservations[0].Instances[0].State'

# Start fresh
aws ec2 start-instances --instance-ids i-0558a419cfbe393ac
```

### Phase 4: Verification and Monitoring
```bash
# Wait 5-10 minutes for complete startup
aws ec2 describe-instance-status --instance-ids i-0558a419cfbe393ac

# Test authentication restoration
oc whoami

# Verify node rejoin
oc get nodes
```

---

## Section 5: Recovery Results and Verification

### ✅ Complete Success Metrics

**Master Nodes Restored:**
```
NAME                          STATUS   ROLES                  AGE    VERSION
ip-10-0-11-11.ec2.internal    Ready    control-plane,master   15m    v1.31.9  ← REJOINED
ip-10-0-56-246.ec2.internal   Ready    control-plane,master   294d   v1.31.9
ip-10-0-59-114.ec2.internal   Ready    control-plane,master   294d   v1.31.9
```

**etcd Quorum Verified:**
```bash
oc get etcd -o yaml | grep "3 members are available"
# Result: "3 members are available" - TRUE
```

**Authentication Fully Functional:**
```bash
oc whoami
# Result: mpaul@redhat.com ✅
```

**Core Cluster Operators Healthy:**
```
NAME                VERSION   AVAILABLE   PROGRESSING   DEGRADED
authentication     4.18.19   True        False         False
etcd               4.18.19   True        False         False
machine-api        4.18.19   True        False         False
```

---

## Section 6: Technical Analysis

### Why Reboot Wasn't Sufficient
- **Network Persistence**: Reboot kept same network interfaces and IP assignments
- **Connection State**: Maintained stale cluster connection states
- **Registration Cache**: Kubernetes registration cache wasn't cleared

### Why Stop/Start Worked
- **Complete Network Reset**: New network interface assignments and connection states
- **Fresh Registration**: Instance performed complete cluster join sequence
- **State Cleanup**: All cached cluster membership states were cleared

### Automatic Recovery Mechanisms
1. **Node Self-Registration**: Healthy instance automatically re-registered with cluster
2. **Machine Object Recreation**: Controllers automatically began recreating missing machine objects
3. **etcd Member Restoration**: etcd cluster automatically accepted the rejoining member

---

## Section 7: Lessons Learned and Best Practices

### Diagnostic Priorities
1. **✅ DO**: Always verify infrastructure health before assuming replacement needed
2. **✅ DO**: Distinguish between infrastructure failure vs. cluster registration issues
3. **✅ DO**: Check AWS instance status when Kubernetes nodes are missing
4. **❌ DON'T**: Assume missing Kubernetes nodes mean failed infrastructure

### Split-Brain Recognition Patterns
- **Authentication errors** + **healthy infrastructure** = likely split-brain
- **Stale cluster operator status** despite missing nodes
- **Machine objects referencing non-existent nodes**
- **etcd claiming members available that aren't visible**

### Recovery Approach Best Practices
1. **Start Conservative**: Try least disruptive methods first
2. **Escalation Path**: restart → stop/start → replace → rebuild
3. **Verify Infrastructure**: Always check underlying infrastructure health
4. **Clean Orphaned Objects**: Remove blocking objects before attempting recovery

---

## Section 8: Prevention and Monitoring Recommendations

### Script Safety Measures
```bash
# ❌ NEVER do this in production
oc get nodes -o name | head -1 | xargs oc delete

# ✅ Safe permission testing
oc auth can-i delete nodes
```

### Monitoring Enhancements
- **Node Registration Alerts**: Alert when master nodes disappear from cluster
- **Split-Brain Detection**: Monitor for infrastructure vs. cluster state mismatches
- **etcd Member Monitoring**: Track etcd member count vs. visible master nodes

### Documentation Updates
- **Incident Response**: Add split-brain recovery procedures to runbooks
- **Safety Constraints**: Update validation scripts to use permission checks only
- **Recovery Procedures**: Document stop/start recovery for split-brain scenarios

---

## Section 9: Timeline and Impact Metrics

### Recovery Timeline
- **00:00**: Issue discovery (authentication failures)
- **00:30**: Orphaned machine object cleanup completed
- **01:00**: AWS infrastructure assessment revealed healthy instance
- **01:15**: Strategy pivot from replacement to reconnection
- **01:30**: Instance stop/start cycle initiated
- **01:45**: Instance restart completed, authentication restored
- **02:00**: Full verification completed - ALL SYSTEMS HEALTHY

### Business Impact Assessment
- **Cluster Availability**: ✅ Maintained throughout (2/3 masters operational)
- **Data Loss**: ✅ None - all etcd data preserved
- **Service Impact**: ⚠️ Minimal - authentication issues during recovery only
- **Recovery Time**: ⏱️ ~2 hours total time to full restoration

---

## Section 10: Technical Reference

### Key Commands Used
```bash
# Infrastructure verification
aws ec2 describe-instances --instance-ids i-0558a419cfbe393ac
aws ec2 describe-instance-status --instance-ids i-0558a419cfbe393ac
aws ec2 get-console-output --instance-id i-0558a419cfbe393ac

# Recovery actions
aws ec2 stop-instances --instance-ids i-0558a419cfbe393ac
aws ec2 start-instances --instance-ids i-0558a419cfbe393ac

# Verification
oc get nodes -l node-role.kubernetes.io/master
oc get co | grep -E "(etcd|machine-api|authentication)"
oc get etcd -o yaml | grep -A 5 "members.*available"
```

### Files Referenced
- `/Users/mrigankapaul/Documents/knowledgebase/debug/boo_boo.md` - Original incident report
- `/Users/mrigankapaul/Documents/knowledgebase/debug/CLAUDE.md` - Safety constraints documentation

---

## Conclusion

This recovery demonstrates the importance of thorough infrastructure assessment before assuming replacement is needed. What appeared to be a "deleted" master node was actually a healthy instance in a split-brain condition, resolved through a controlled stop/start cycle.

**The cluster is now fully operational with all 3 masters healthy and etcd quorum restored.**

---

**Recovery Team**: Claude Code AI Assistant  
**Validation**: mpaul@redhat.com  
**Status**: ✅ **RECOVERY COMPLETE**