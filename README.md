# Kubect

Kubect is a text focused Emacs interface for inspecting and operating Kubernetes
clusters through the `kubectl` CLI you already use.  It is designed for moving
between contexts and namespaces without hiding the command line: browser,
report, log, stream, and compilation buffers show the underlying invocation.

Kubect does not bundle credentials, contact a service, or depend on a specific
cluster, namespace, project directory, or external Emacs package.

This project was developed with AI assistance for tests and documentation, with human review required for every change.

![Resource browser](.github/assets/screenshots/browser.png)

<details>
<summary>More screenshots</summary>

Live logs for the pod at point, next to its session.

![Log stream](.github/assets/screenshots/logs.png)

Restart triage for a crashing pod, with events, describe output and logs from before and after the restart.

![Restart triage](.github/assets/screenshots/triage.png)

A read only manifest view with YAML highlighting.

![Manifest view](.github/assets/screenshots/manifest.png)

The xray report shows owners, related services and recent events for a resource.

![Xray report](.github/assets/screenshots/xray.png)

Node capacity compares requests, limits and live usage per node.

![Node capacity](.github/assets/screenshots/nodes.png)

The home report gives a quick pulse of the current namespace.

![Home report](.github/assets/screenshots/home.png)

</details>

## Feature showcase

- **Browse every resource:** open any resource that `kubectl get` supports,
  including custom resources.  Each text first session retains its context,
  namespace, filters, sorting, marks, and command history.
- **Work across clusters:** keep several independent sessions open, move
  between contexts and namespaces, or inspect a resource across all namespaces
  without Kubect selecting a scope for you.
- **Investigate incidents:** move from a resource to manifests, describe
  output, events, current or previous logs, restart window analysis, dependency
  x rays, resource graphs, rollout state, and related resources.
- **Inspect platform concerns:** use namespace, node capacity, network, RBAC,
  policy guardrail, cost signal, and configured CRD reports.  Metrics server
  and Prometheus reports remain optional.
- **Make changes:** editable manifests offer `kubectl diff` before
  apply.  Apply, exec, port-forwarding, rollout restarts, and remote file writes
  require confirmation, with an additional safeguard for production contexts.
- **Use remote hosts:** from Tramp, Kubect uses the remote
  `kubectl`, so the remote host's kubeconfig and credentials stay in control.

### Custom resources and CRD views

The normal resource browser discovers listable resources with `kubectl
api-resources`, so installed CRDs appear beside built in Kubernetes resources
without package changes.  Use `C-c k b` and select the CRD by its resource
name.

For a repeatable, compact view, configure a name, resource, and `kubectl
custom-columns` expression:

```elisp
(setq kubect-crd-views
      '(("widgets"
         :resource "widgets.example.io"
         :columns "NAMESPACE:.metadata.namespace,NAME:.metadata.name,PHASE:.status.phase,AGE:.metadata.creationTimestamp")))
```

Run `M-x kubect-crd-view RET widgets RET` to open that view across all
namespaces in the current context.  Add more entries to `kubect-crd-views` for
other operators and APIs.  These views are read only and use the same explicit
context handling as the rest of Kubect.

## Comparison

- [Kubel](https://github.com/abrochard/kubel) provides a focused resource browser with per buffer context and namespace selection, while Kubect adds asynchronous reports, incident workflows, and mandatory confirmations for state changes and connection opening.
- [kubernetes-el](https://github.com/kubernetes-el/kubernetes-el) provides a broad Kubernetes dashboard, while Kubect favors lightweight text buffers, literal `kubectl` commands, and independent per session workflows.
- [Kubed](https://github.com/emacsmirror/kubed) offers a richer resource specific interface, while Kubect favors generic resource sessions, visible `kubectl` commands, and incident focused reports.

## Requirements

- Emacs 28.2 or later.
- A `kubectl` executable on `exec-path` (customize `kubect-kubectl-command` if
  needed).
- A working kubeconfig only when you run commands that query a cluster.

Optional integrations are detected at runtime and are never required:

- `transient` adds command dispatch menus. Ordinary key bindings remain usable
  without it.
- `consult` improves completion. Standard `completing-read` is the fallback.
- Manifests open with YAML highlighting. Kubect uses `yaml-mode` if installed, then the builtin `yaml-ts-mode` when its grammar is present, and plain `text-mode` otherwise.
- `vterm`, `eat`, and `ghostel` can host exec sessions when selected. `term` is
  built in and remains the default.
- `metrics-server` enables `kubectl top` data. Unavailable metrics produce a
  readable error rather than a dependency failure.
- Prometheus is disabled unless `kubect-prometheus-url` or
  `kubect-prometheus-query-function` is configured.

Kubect also works from a Tramp buffer when `kubectl` is available on the remote
host.  Set `kubect-kubectl-command` in a connection local profile when remote
hosts use a different executable path.

## Installation

Clone or place this directory anywhere on your machine, then add it to
`load-path` and load the entry point:

```elisp
(add-to-list 'load-path "/path/to/kubect")
(require 'kubect)
```

With `use-package`:

```elisp
(use-package kubect
  :vc (:url "https://github.com/guitmz/kubect"
       :branch "main"))
```

With Elpaca:

```elisp
(elpaca (kubect :host github :repo "guitmz/kubect")
  (require 'kubect))
```

With Emacs 29 or later and the built in `package-vc` command:

```elisp
(require 'package)
(package-vc-install '(kubect :url "https://github.com/guitmz/kubect.git"))
(require 'kubect)
```

With straight.el:

```elisp
(straight-use-package
 '(kubect :type git :host github :repo "guitmz/kubect"))
(require 'kubect)
```

Kubect does not require a particular package manager or archive.

## Quick start

Bind the Kubect prefix map to a key of your choice:

```elisp
(global-set-key (kbd "C-c k") kubect-prefix-map)
```

Then `C-c k b` opens a resource browser, `C-c k .` opens the home report and
`C-c k B` switches between live sessions.

In a session buffer:

- `g` refreshes and `w` toggles a timed refresh
- `RET` views a manifest and `D` describes the resource
- `l` opens logs
- `c` and `n` change context and namespace
- `C-c f` filters a named table column
- `?` opens the command menu when Transient is installed

Use `C-c <left>` and `C-c <right>` to move through a session's browsing
history, including its scope, filters, and sort order.

Use `C-c l` for a label selector such as `app=api` and `C-c d` for a field
selector such as `status.phase=Running`. Empty input clears the selector.
Kubectl applies these selectors before returning results. They are cleared
when the session changes context, namespace, or resource type.

Use `C-c v` to select a resource view. The pod `placement` view shows the
node, phase, and IP. Add views with `kubect-resource-views`:

```elisp
(setq kubect-resource-views
      '(("placement" :resource "pods"
         :columns "NODE:.spec.nodeName,PHASE:.status.phase,IP:.status.podIP")
        ("widgets" :resource "widgets.example.io"
         :columns "PHASE:.status.phase")))
```

Kubect adds the name and, when needed, namespace columns. Choose `<default>`
to return to the normal table.

Use `C-c K` to select a kubeconfig and context for the current session. Use
`C-u C-c K` to return to the default kubeconfig. Related buffers keep their
original selection. A remote session requires a kubeconfig on the same host.

The resource graph shows pod references to configuration, storage, service
accounts, and nodes. For configuration, storage, and service accounts, it
also finds referencing pods in the current namespace.

The browser retains its own context and namespace, so multiple sessions can
target different clusters safely.  Use `C-c k N` for a view across namespaces.
Read only reports and browser refreshes run asynchronously by default.  `C-c
C-k` cancels a running refresh. `C-c C-e` opens the full failure message.
Manifest views are read only, bookmarkable standard Emacs buffers. Press `g` or
use `revert-buffer` to fetch the same resource again in its original scope.

## Configuration

Customize Kubect with `M-x customize-group RET kubect RET`.  Common settings:

```elisp
(setq kubect-default-resource "pods"
      kubect-watch-interval 5
      kubect-exec-backend 'term)
```

To use a different `kubectl` executable on a particular Tramp host, define a
connection local profile in your Emacs configuration:

```elisp
(connection-local-set-profile-variables
 'kubect-remote
 '((kubect-kubectl-command . "/opt/bin/kubectl")))
(connection-local-set-profiles
 '(:application tramp :machine "cluster-host")
 'kubect-remote)
```

Project defaults may live in a local `.k8s-locals.el` containing one
plist, for example:

```elisp
(:context "example-context" :namespace "example-namespace" :resource "pods")
```

Do not commit that file: it is ignored because it can reveal environment
details.  `kubect-persist-sessions` is disabled by default. Enable it only if
you want context and namespace information written under your Emacs directory.

## Safety model

Kubect invokes `kubectl` with literal argument lists for normal processes.
Its displayed shell commands are quoted for readability and compilation
buffers. Actions that change cluster state or open connections ask for an
explicit yes/no confirmation by default: apply, edited manifest apply, remote
file create/save/rename/delete, rollout restart, exec, and port-forward.
Contexts matching `kubect-prod-context-regexp` are labelled as production
contexts.

Set `kubect-confirm-mutating-commands` to nil only if you intentionally accept
weaker safeguards. Production context confirmations remain in force.
Review a buffer with `kubect-diff-buffer` before applying it.  Kubect never
selects a context, namespace, or credential source on your behalf.

## Troubleshooting

- **`kubectl` not found:** set `kubect-kubectl-command` to an executable name
  or absolute executable path available to Emacs.
- **Timeout or authentication failure:** increase `kubect-command-timeout` if
  appropriate, repair kubeconfig/cluster access, or set
  `kubect-credential-refresh-command` to document your own refresh command.
- **`top` fails:** ensure the target cluster provides metrics-server. Or use
  normal resource and log views instead.
- **A report is stale:** press `C-c C-e` for the retained error and `C-c C-k`
  to cancel a running request before refreshing.

## Tests

The ERT suite is hermetic and requires no cluster, network, credentials, or
external packages:

```sh
emacs -Q --batch -L . -L tests -l tests/run-tests.el
```

CI covers Emacs 28.2, 29.4, 30.2, and 31.1 on Linux.

See [CONTRIBUTING.md](CONTRIBUTING.md) for style, safety, and test guidance.

## Support

If Kubect is useful to you, you can support its development on
[Buy Me a Coffee](https://buymeacoffee.com/guitmz).

<a href="https://buymeacoffee.com/guitmz"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>

<img src=".github/assets/bmc_qr.png" alt="Buy Me a Coffee QR code" width="160">
