# Lab 03: Route returns 503

## Problem

The pod is Running and the Route exists, but the URL returns 503.

## Reproduce

```bash
oc apply -f broken.yaml
oc rollout status deployment/route-demo
curl -skI "https://$(oc get route route-demo -o jsonpath='{.spec.host}')"
```

## Investigate

Follow the traffic one hop at a time:

```bash
oc describe route route-demo
oc describe service route-demo
oc get endpointslices -l kubernetes.io/service-name=route-demo
oc logs deployment/route-demo
oc get pod -l app=route-demo \
  -o jsonpath='{.items[0].spec.containers[0].ports}{"\n"}'
```

Compare the port in the endpoints with the port the container listens on.

**My output:**

```text
[PASTE YOUR REAL OUTPUT]
```

## Fix

```bash
diff broken.yaml fixed.yaml
oc apply -f fixed.yaml
curl -skI "https://$(oc get route route-demo -o jsonpath='{.spec.host}')"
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
