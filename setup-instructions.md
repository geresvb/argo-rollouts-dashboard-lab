# Argo Rollout Dashboard on ArgoCD

This lab builds everything from scratch on a new minikube cluster:

- Argo CD is installed once with Helm, with the [Argo Rollouts UI extension](https://github.com/argoproj-labs/rollout-extension) enabled.
- Argo CD then installs Argo Rollouts (Helm chart) and a blue-green demo app from this folder, published as its own Git repository.
- The Rollout view is shown inside the Argo CD UI.

## Versions

| Component | Version |
|---|---|
| Argo CD | v3.5.7 (Helm chart `argo/argo-cd` 10.11.7) |
| rollout-extension | v0.4.1 (needs Argo CD v3.5+; use v0.3.x for older Argo CD) |
| Argo Rollouts | v1.10.2 (Helm chart `argo/argo-rollouts` 2.43.12) |

## Repository layout

```
├── bootstrap/
│   ├── values-argocd.yaml   # Helm values: enables the extension
│   └── root-app.yaml        # Application "root" -> apps/
├── apps/                    # folder tracked by the root app
│   ├── argo-rollouts.yaml   # Application: argo-rollouts Helm chart
│   ├── rollout-demo.yaml         # Application -> demo/
│   └── rollout-canary-demo.yaml  # Application -> demo-canary/
├── demo/                    # blue-green Rollout + active/preview Services
└── demo-canary/             # canary Rollout + public/stable/canary Services
```

Run every command from this folder.

## Step 1: Recreate the cluster

```bash
minikube delete
minikube start
```

## Step 2: Install Argo CD with the Rollout extension

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo

helm upgrade --install argocd argo/argo-cd \
  --version 10.11.7 \
  --namespace argocd \
  --create-namespace \
  --values bootstrap/values-argocd.yaml

kubectl rollout status deployment/argocd-server -n argocd
```

Check that the init container downloaded the extension:

```bash
kubectl logs deployment/argocd-server -n argocd -c rollout-extension
kubectl exec deployment/argocd-server -n argocd -- ls -R /tmp/extensions
```

## Step 3: Log in to Argo CD

In a separate terminal, keep the port-forward running:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Get the admin password and log in:

```bash
ARGO_CD_PASSWORD=$(kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 -d)

argocd login localhost:8080 --username admin --password "$ARGO_CD_PASSWORD" --insecure
```

The UI is at https://localhost:8080 (user `admin`, same password).

## Step 4: Publish this folder as a Git repository

Create an empty **public** repository on GitHub named `argo-rollouts-dashboard-lab` (public, so Argo CD needs no credentials), then:

```bash
git init -b main
git add .
git commit -m "Argo Rollouts dashboard on Argo CD lab"
git remote add origin https://github.com/geresvb/argo-rollouts-dashboard-lab.git
git push -u origin main
```

If you use a different repository URL, change `repoURL` in `bootstrap/root-app.yaml` and `apps/rollout-demo.yaml` before committing.

## Step 5: Apply the root Application

```bash
kubectl apply -f bootstrap/root-app.yaml
```

The root app creates the three Applications in `apps/`. The demo apps may fail its first sync attempts while the Rollout CRD is still being installed; they retry on their own.

```bash
argocd app list
argocd app wait root argo-rollouts rollout-demo rollout-canary-demo --health --sync --timeout 300
kubectl argo rollouts get rollout rollout-bluegreen -n rollout-dashboard-lab
```

## Step 6: See the Rollout dashboard in Argo CD

1. Open https://localhost:8080 and open the `rollout-demo` application.
2. Click the `rollout-bluegreen` resource of kind `Rollout`.
3. Open the **Rollout** tab. It shows the strategy, the revisions and their ReplicaSets, like the standalone Argo Rollouts dashboard.

## Step 7: Run a blue-green update through Git

Change the colour in `demo/rollout.yaml`:

```yaml
        - name: APP_COLOR
          value: "blue"
```

```bash
git commit -am "Switch color to blue"
git push
argocd app get rollout-demo --refresh
```

Argo CD syncs the change, and the Rollout pauses before promotion (`autoPromotionEnabled: false`), so the application health becomes `Suspended`. In the Rollout tab there are now two revisions: the active one (green) and the preview one (blue).

Compare both services (each command prints a URL to open):

```bash
minikube service rollout-bluegreen-active -n rollout-dashboard-lab --url
minikube service rollout-bluegreen-preview -n rollout-dashboard-lab --url
```

Promote the new version:

```bash
kubectl argo rollouts promote rollout-bluegreen -n rollout-dashboard-lab
```

You can also promote from the Argo CD UI: open the menu of the `Rollout` resource and choose the `promote-full` action.

The active service now serves blue and the application returns to `Healthy`.

## Step 8: Run a canary update through Git

The `rollout-canary-demo` application tracks `demo-canary/`: a Rollout with 5 replicas and the steps 20% → manual pause → 60% → 30 second pause → 100%. Without a traffic router, the weight is approximated by pod count (20% of 5 pods is 1 canary pod).

Open the application in the Argo CD UI, click the `rollout-canary` resource and open the **Rollout** tab. It shows the canary steps and the current weight.

Change the colour in `demo-canary/rollout.yaml`:

```yaml
        - name: APP_COLOR
          value: "purple"
```

```bash
git commit -am "Canary: switch color to purple"
git push
argocd app get rollout-canary-demo --refresh
```

The Rollout starts one canary pod and pauses at step 1, so the application health becomes `Suspended`.

See the mixed traffic on the public service (about one request in five returns the new colour):

```bash
kubectl port-forward svc/rollout-canary-public -n rollout-canary-lab 3002:3000
```

Open http://localhost:3002 and reload several times. `rollout-canary-stable` and `rollout-canary-canary` reach only the old or only the new pods.

Continue the rollout:

```bash
kubectl argo rollouts promote rollout-canary -n rollout-canary-lab
```

It moves to 60%, waits 30 seconds and finishes at 100%. To cancel instead and go back to the stable version:

```bash
kubectl argo rollouts abort rollout-canary -n rollout-canary-lab
```

## Troubleshooting

**The Rollout tab does not appear**

- Hard-refresh the browser (Ctrl+Shift+R); the UI caches its extension bundle.
- Check the init container log from Step 2. A failed download leaves `/tmp/extensions` empty.
- Check the version pairing: extension v0.4.x works only with Argo CD v3.5+, v0.3.x only with older versions.

**`rollout-demo` stays in a sync error**

Check that `argo-rollouts` is Synced and Healthy, then retry:

```bash
argocd app sync rollout-demo
```

**The Services show OutOfSync**

The Rollouts controller adds a `rollouts-pod-template-hash` key to each Service selector. If Argo CD reports this as drift, add to `apps/rollout-demo.yaml` under `spec`:

```yaml
  ignoreDifferences:
    - kind: Service
      jsonPointers:
        - /spec/selector
```

**Argo CD cannot read the repository**

The repository must be public, or registered with `argocd repo add`.

## Cleanup

```bash
kubectl delete -f bootstrap/root-app.yaml
minikube delete
```
