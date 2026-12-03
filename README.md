# morioh-cho-gitops

Everything that runs on the home k3s cluster, synced by Argo CD: **[mediasafe.space](https://mediasafe.space)**
first, and the tools beside it. The cluster is one VM, `hermit` on the Proxmox host `joseph`, a mini
PC at home, reached from the internet only through a Cloudflare Tunnel.
(Morioh-cho is the town everything here lives in; this repository was `mediasafe-gitops` until it
ran more than MediaSafe.) The app's code, its CI, and the Terraform for Cloudflare
live in **[Joyaroin/MediaSafe](https://github.com/Joyaroin/MediaSafe)**; this repository is the
desired state of the cluster, and **a commit here is the only way the cluster changes**: Argo CD
syncs automatically, prunes what is removed, and reverts hand edits. The decision record
is [ADR 0001 in the app repo](https://github.com/Joyaroin/MediaSafe/blob/main/docs/adr/0001-deploy-to-k3s-on-linode-with-gitops.md).

## What runs on the cluster

| | |
|---|---|
| **Argo CD** | Syncs this repo, app-of-apps from `bootstrap/root.yaml`. Manages its own install too |
| **cloudflared** | The Cloudflare Tunnel: the only way in from the internet. It dials out, so the home network opens no ports |
| **Traefik** + **Gateway API** | Behind the tunnel: a `Gateway` with HTTPS listeners per hostname, and an `HTTPRoute` per app |
| **cert-manager** | Let's Encrypt certificates for every listener, issued through DNS-01 on Cloudflare |
| **SOPS** + **KSOPS** | Every secret is a `*.enc.yaml` Secret in this repo with its values encrypted; Argo CD decrypts them at sync with the cluster's age key ([ADR 0004](https://github.com/Joyaroin/MediaSafe/blob/main/docs/adr/0004-keep-cluster-secrets-in-git-with-sops.md)) |
| **MediaSafe** ×2 | `mediasafe-staging` and `mediasafe-prod` from one Helm chart: the Next.js app, a Valkey cache, a migration Job that runs before each rollout, and a nightly CronJob. Both run on `hermit`, the only node (`nodeSelector` in `values-<env>.yaml`) |
| **Tailscale operator** | Puts things on the tailnet instead of the internet: an Ingress with class `tailscale` becomes its own tailnet device with HTTPS |

Deploys are commits too: CI in the app repo writes a new image tag to
`charts/mediasafe/values-staging.yaml` on every merge (the `Deploy MediaSafe … to staging`
commits), and a promote workflow copies it to `values-prod.yaml`.

## Layout

| Path | What |
|---|---|
| `bootstrap/root.yaml` | The one Application applied by hand. It syncs `apps/` |
| `apps/` | One Application per thing that runs, including Argo CD itself |
| `platform/<name>/` | Values for the platform charts, plus anything that runs beside them |
| `charts/mediasafe/` | The app: Deployment, Service, route, migration Job, nightly sweep, Valkey. `values-<env>.yaml` per environment |
| `secrets/mediasafe/<env>/` | MediaSafe's Secrets, SOPS-encrypted: the second source of each MediaSafe app |
| `.sops.yaml` | Which files SOPS encrypts, and the age public key it encrypts to |
| `platform/edge/` | The one Gateway, and the Let's Encrypt issuers with their Cloudflare token |
| `platform/tailscale-operator/` | The operator's values, and its OAuth client (SOPS-encrypted) |
| `platform/forgejo-projects/` | Deploys every repo in Forgejo's `projects` organisation that has `deploy/chart`, into its own `proj-*` namespaces |
| `bootstrap/install` | Installs Argo CD on a fresh cluster, with the age key from Bitwarden. Run once per cluster |

## Bootstrapping a cluster

Needs k3s on the node and the kubeconfig. The VM and everything on it below Kubernetes (k3s and
its config, the firewall, Tailscale) come from the `core-infra` repository
on Forgejo: Terraform builds the VM, `ansible/playbooks/hermit.yml` sets it up. Then fetch the
kubeconfig:
`scp hermit:.kube/config ~/.kube/homelab.yaml`, with `server:` changed to
`https://100.80.32.26:6443`, the node's Tailscale address.

```sh
export KUBECONFIG=~/.kube/homelab.yaml
export BW_SESSION="$(bw unlock --raw)"   # bootstrap/install reads the age key from Bitwarden
bootstrap/install
```

Argo CD reads this repository over public HTTPS with no credential, so there is no deploy key to
restore.

That is all a rebuild needs, even after losing the disk: every secret is in git, and the one key
that decrypts them is in Bitwarden (`homelab/sops-age-key`). A reboot needs nothing at all.

## Secrets

Each Secret is a manifest named `*.enc.yaml`, next to the app that uses it, with its `data` /
`stringData` values encrypted by SOPS; names, labels and sync-wave annotations stay readable.
Each folder holding one has a `kustomization.yaml` and a `secret-generator.yaml` (the KSOPS
generator) that lists its encrypted files. Your copy of the age key goes in
`~/.config/sops/age/keys.txt` (`bw get notes homelab/sops-age-key`).

```sh
sops platform/cloudflared/tunnel-token.enc.yaml     # edit in place; saved encrypted
git commit -am "…" && git push                      # Argo CD syncs the new value
kubectl -n cloudflared rollout restart deploy/cloudflared   # pods read Secrets at start
```

A new Secret: write the manifest, run `sops -e -i <file>.enc.yaml`, add the file to its folder's
`secret-generator.yaml`, and commit. Never commit the unencrypted file. A project on Forgejo keeps
its Secrets here too, never in its own repo.

## Signing in to Argo CD

https://argocd.mediasafe.space, with Google. Only `adhamseddik546@gmail.com` gets a role
(`platform/argocd/values.yaml`); anyone else who signs in sees nothing. The client's id and
secret are SOPS-encrypted in `platform/argocd-public/google-oidc.enc.yaml`. There is no local
admin account. If sign-in breaks,
`argocd --core` talks to Kubernetes directly, with no Argo login.

## Ordering

`apps/` syncs in waves (`argocd.argoproj.io/sync-wave`): the Gateway API CRDs (-3), then Traefik
and cert-manager (-2), then the edge (-1), then everything else. Argo CD's config gives each
Application a health, so a wave waits for the previous one to be **Healthy**, not just created.

## Upgrading Argo CD

Change `targetRevision` in `apps/argocd.yaml` and commit. `bootstrap/install` reads the same
line, so a rebuild installs whatever version is committed.
