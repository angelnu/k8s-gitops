# Label Studio (label printer)

[angelnu/label-studio](https://github.com/angelnu/label-studio) — local label
designer for the **Brother PT-P750W** label printer (FastAPI backend + vanilla
frontend on port 8080, labels persisted as JSON sources + rendered PNGs).

> Not to be confused with the Heartex/HumanSignal "Label Studio" data-annotation
> tool: this is the user's own PT-P750W label designer, no database and no
> built-in auth.

- **Image:** `ghcr.io/angelnu/label-studio`, built by the repo's
  `.github/workflows/docker.yml` (tags `latest`, `sha-<short>`, `vX.Y.Z`).
  The HelmRelease pins `latest` by digest; bump together with the CI run.
- **Storage:** cephfs PVC `${MY_APP}-pvc` (component `components/cephfs_pvc`)
  mounted at `/app/labels`.
- **Database:** none — the app stores labels as files.
- **Routing:** Envoy Gateway HTTPRoute
  `label-studio.pub.<cluster-domain>` (pub only), routeboard group `Printers`,
  protected by the authentik forward-auth `SecurityPolicy` (the app itself has
  no auth).
- **Printer address:** set `LABEL_STUDIO_PRINTER_HOST` in
  `vars/settings.yaml` (global-settings ConfigMap) to the printer's
  hostname/IP **before** first use — until then
  `/api/health` reports `configured:false` and print requests answer 503
  (with the current placeholder value printing will fail).
