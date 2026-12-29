# Lab 01: Pod killed with exit code 137

## Problem

The pod starts, dies and restarts again and again.

## Reproduce

```bash
kubectl apply -f broken.yaml
kubectl get pods -l app=memory-demo -w
```

## Investigate

```bash
kubectl describe pod -l app=memory-demo
kubectl get pod -l app=memory-demo \
  -o jsonpath='{.items[0].status.containerStatuses[0].lastState.terminated}'
```

Look for the reason and exit code. Exit code 137 is 128 + 9, which means the process received SIGKILL.

**My output:**

```text
[PASTE YOUR REAL OUTPUT]
```

## Fix

```bash
diff broken.yaml fixed.yaml
kubectl apply -f fixed.yaml
kubectl rollout status deployment/memory-demo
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
kubectl delete -f fixed.yaml
```
