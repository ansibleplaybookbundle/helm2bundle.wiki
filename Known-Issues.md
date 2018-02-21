# Issues due to not using tiller

There is some discussion of drawbacks [here](https://github.com/kubernetes/helm/issues/2722#issuecomment-320054682)

# Issues due to running in OpenShift

## redis

Found in the deployment resource details after observing that deployment was failing:

```
message: 'pods "ee3658f8-f55a-434c-a59a-af19f917c760-redis-5d84c85d96-" is forbidden:
        unable to validate against any security context constraint: [fsGroup: Invalid
        value: []int64{1001}: 1001 is not an allowed group spec.containers[0].securityContext.securityContext.runAsUser:
        Invalid value: 1001: must be in the ranges: [1000110000, 1000119999]]'
      reason: FailedCreate
      status: "True"
      type: ReplicaFailure
```