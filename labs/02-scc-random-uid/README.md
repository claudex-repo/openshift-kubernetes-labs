# Lab 02: Image runs in Docker but crashes on OpenShift

## Problem

The standard `nginx` image works in Docker but goes into CrashLoopBackOff on OpenShift.

## Reproduce

```bash
oc apply -f broken.yaml
oc get pods -l app=scc-demo -w
```

## Investigate

```bash
oc logs deployment/scc-demo --previous
oc get pod -l app=scc-demo \
  -o jsonpath='{.items[0].metadata.annotations.openshift\.io/scc}{"\n"}'
oc get pod -l app=scc-demo \
  -o jsonpath='{.items[0].spec.containers[0].securityContext}{"\n"}'
```

Which SCC was applied, and which user ID was the container given? Which folder could it not write to?

**My output:**

```text
[PASTE YOUR REAL OUTPUT]
```

## Fix

Use an image built to run without root. Don't grant the `anyuid` SCC just to make the error go away.

```bash
diff broken.yaml fixed.yaml
oc apply -f fixed.yaml
oc rollout status deployment/scc-demo
```

**My output:**

```text
[PASTE YOUR REAL OUTPUT]
```

## RCA

- **Root cause:** [IN YOUR OWN WORDS]
- **Fix:** [WHAT YOU CHANGED AND WHY]
- **Prevention:** [HOW YOU WOULD CATCH THIS EARLIER]

## Clean up

```bash
oc delete -f fixed.yaml
```
