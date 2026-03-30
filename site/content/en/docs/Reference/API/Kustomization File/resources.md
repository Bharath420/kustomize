---
title: "resources"
linkTitle: "resources"
type: docs
weight: 20
description: >
    Resources to include.
---

Each entry in this list must be a path to a _file_, or a path (or URL) referring to another
kustomization _directory_, e.g.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- myNamespace.yaml
- sub-dir/some-deployment.yaml
- ../../commonbase
- github.com/kubernetes-sigs/kustomize/examples/multibases?ref=v1.0.6
- deployment.yaml
- github.com/kubernetes-sigs/kustomize/examples/helloWorld?ref=test-branch
```

Resources will be read and processed in depth-first order.

Files should contain k8s resources in YAML form. A file may contain multiple resources separated by
the document marker `---`.  File paths should be specified _relative_ to the directory holding the
kustomization file containing the `resources` field.

Directory specification can be relative, absolute, or part of a URL. The directory must contain a `kustomization.yaml` file.

## URL Format for Remote Resources

Kustomize supports HTTPS and SSH git clone URLs with optional directory paths and query parameters:

**Format:** `https://github.com/owner/repo//path/to/dir?ref=version&timeout=120`

**Supported query parameters:**
- `ref` - A git fetch-able ref (branch, tag, or full commit hash)
- `timeout` - Timeout in seconds (default: 27s)
- `submodules` - Whether to clone submodules (default: true)

**Examples:**
```yaml
resources:
# Remote directory with specific version
- https://github.com/kubernetes-sigs/kustomize//examples/multibases/dev/?ref=v3.3.1

# SSH clone
- git@github.com:owner/repo//path/to/kustomization

# Remote file (must use raw GitHub URL)
- https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/examples/helloWorld/deployment.yaml
```

**Note:** Remote files must use raw GitHub URLs (raw.githubusercontent.com), not regular GitHub URLs.

For more details and examples, see [remoteBuild.md](https://github.com/kubernetes-sigs/kustomize/blob/master/examples/remoteBuild.md).

### Legacy URL Format

The [hashicorp go-getter URL format](https://github.com/hashicorp/go-getter#url-format) is still supported for backwards compatibility but is no longer recommended.
