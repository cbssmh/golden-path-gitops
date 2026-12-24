# Golden Path GitOps

Kubernetes desired state for the
[Golden Path platform](https://github.com/cbssmh/golden-path-deployment-platform).
Argo CD reads this repository; nobody applies these files by hand.

| Path | Contents |
| --- | --- |
| `applications/`, `projects/` | What Argo CD deploys and what each part may touch |
| `platform/` | Admission rules, resource limits, ServiceAccount |
| `services/service-a/` | The example service |
| `tests/` | Static checks and deliberately broken examples |

## Change the service image

Edit the `image:` digest in `services/service-a/base/deployment.yaml`.

## Release

Every Application in `applications/root/` points to the same tag. Set the new
tag there, merge, then create that annotated tag.

## Check

```bash
./scripts/validate.sh
```

Requires `kubectl`, `kubeconform`, and `ruby`.
