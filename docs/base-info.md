# Arquitectura DevOps al centre educatiu

## 1. Resum executiu

Aquest document defineix l'arquitectura de la plataforma permanent de
desplegament continu (CI/CD) i posada en producció per als projectes web
dels alumnes.

Les tres decisions estructurals principals són:

1. **Sistema base:** **Ubuntu Server (*bare-metal*)** sobre les dues
màquines físiques ProLiant ML10 Gen9. Atès que la plataforma és
permanent (no es reinstal·la cada curs) i els alumnes no administren la
infraestructura, la virtualització amb Proxmox només afegiria capes de
manteniment i consum de memòria innecessaris.
2. **Eines d'IaC per capes:** **Ansible** per a la configuració del
sistema operatiu, seguretat, còpies de seguretat i serveis amb Podman
(usant *Quadlets* de systemd), **JCasC** per a Jenkins, i **ArgoCD +
Helm** per gestionar tot el que s'executa dins de Kubernetes.
**Terraform/OpenTofu queda descartat** en no existir capa d'hipervisor
ni núvol per provisionar.
3. **Estructura de repositoris:** model **híbrid per cicle de vida** amb
separació clara entre infraestructura (`platform-infra`), estat GitOps
del clúster (`platform-gitops`) i projectes d'alumnes
(`student-<curs>-<projecte>`), amb documentació *Docs-as-Code* integrada.

---

## 2. Arquitectura física i repartiment de càrregues

Es disposa de dues màquines **HPE ProLiant ML10 Gen9** (32 GB de RAM
cadascuna, dos SSDs en RAID1 per al sistema operatiu).

Per evitar que un únic node *worker* quedi saturat i aprofitar la RAM
disponible al node de *control*, es proposa un **repartiment
equilibrat** separant clarament el pla de control, els serveis CI/QA
(execució fora de K8s amb Podman) i les càrregues de
producció/observabilitat (dins de K8s):

| Servidor | Rol principal | Serveis assignats | Recomanació de memòria |
| :--- | :--- | :--- | :--- |
| **ProLiant 1 (`control`)** | *Control-plane* de Kubernetes + CI/QA amb
**Podman Quadlets** | `kube-apiserver`, `etcd`, `kube-scheduler`,
`kube-controller-manager` + Jenkins, SonarQube, Nexus | Acotar
`MemoryMax=` a systemd i `-Xmx` a les JVM per reservar sempre recursos
prioritaris per a K8s (`control-plane`). |
| **ProLiant 2 (`worker`)** | *Worker* de Kubernetes (GitOps,
observabilitat i apps) | ArgoCD, Prometheus, Grafana, Loki, Grafana
Alloy + aplicacions web dels alumnes | Fixar `requests`/`limits`
estrictes a tots els *deployments* i `ResourceQuota` per *namespace*
d'alumne. |

 > **Nota sobre la instal·lació de Kubernetes:** d'acord amb el criteri
del projecte, la instal·lació inicial del clúster de Kubernetes es farà
de manera manual i es documentarà com a *runbook* reproduïble dins de
`platform-infra/docs/`.

---

## 3. Stack IaC i justificació tecnològica

En lloc de forçar una única eina per a totes les capes, s'adopta el
patró d'assignar cada eina al seu àmbit natural:

| Capa | Eina escollida | Responsabilitat |
| :--- | :--- | :--- |
| **Sistema operatiu i Podman** | **Ansible** | Configuració base
(usuaris, *firewall*, `sysctl`, *hardening*), directoris persistents,
temporitzadors de *backup* i desplegament de Jenkins, SonarQube i Nexus
com a **Podman Quadlets**. |
| **Dins de Kubernetes** | **ArgoCD + Helm** | Desplegament i
sincronització declarativa de Prometheus, Grafana, Loki, Alloy,
*namespaces*, quotes, `NetworkPolicies` i les aplicacions web dels
alumnes. |
| **Configuració de CI** | **JCasC** (*Jenkins Configuration as Code*) |
Declaració de *plugins*, credencials i configuració global de Jenkins
dins del control de versions. |
| **Gestió de secrets** | **SOPS + Age** (o Ansible Vault) |
Emmagatzematge xifrat de credencials, tokens i contrasenyes dins de Git. |
| **Documentació** | **MkDocs** (*Docs-as-Code*) | Portal únic de
documentació generat automàticament a partir dels fitxers Markdown al
costat del codi. |

### Per què no Terraform / OpenTofu?
Terraform està dissenyat per a provisionar recursos via API (màquines
virtuals, xarxes de núvol, DNS). En un entorn *bare-metal* permanent de
dues màquines físiques instal·lades manualment, no aporta valor i
obligaria a mantenir un fitxer d'estat (`tfstate`) durant anys.

---

## 4. Estructura híbrida de repositoris

L'arquitectura de repositoris separa els fitxers per **qui hi escriu i
amb quina freqüència canvien**. Això garanteix seguretat (ArgoCD i els
alumnes mai accedeixen a claus ni inventaris d'Ansible), evita soroll a
l'historial de Git i manté la documentació alineada amb els canvis reals.

```text
organitzacio-centre/
├── platform-infra/              # Configuració de màquines, Podman i documentació mestra
│   ├── ansible/
│   │   ├── inventories/         # control, worker
│   │   ├── playbooks/           # hardening, podman, backups, bootstrap
│   │   └── roles/               # os_base, podman_quadlets, tls, monitoring_host
│   ├── podman/                  # Quadlets (.container, .volume, .network) de Jenkins, Sonar, Nexus
│   ├── docs/                    # MkDocs: arquitectura, runbook manual K8s, guies d'alumnes
│   └── mkdocs.yml               # Configuració del portal únic de documentació
│
├── platform-gitops/             # Únic repo que observa ArgoCD (estat desitjat del clúster)
│   ├── argocd/                  # App-of-Apps i ApplicationSets
│   ├── charts/
│   │   └── student-app/         # Helm chart plantilla estandarditzat per als alumnes
│   ├── platform/                # Helm values / Kustomize: Prometheus, Loki, Grafana, Alloy
│   ├── clusters/prod/           # Namespaces, ResourceQuotas, NetworkPolicies, Ingress
│   └── apps/                    # Fitxers values.yaml / manifestos per curs i projecte
│
├── jenkins-shared-lib/          # (Opcional) Pipelines reutilitzables per construir, analitzar i publicar
│
└── student-<curs>-<projecte>/   # 1 repo per grup/alumne (codi font, Containerfile, Jenkinsfile)
```

### Avantatges clau d'aquesta separació
* **Principi de mínim privilegi:** ArgoCD només requereix accés de
lectura a `platform-gitops`. No té visibilitat sobre `platform-infra`.
* **Historial net:** els *commits* automàtics del *pipeline* (quan
s'actualitza el *tag* d'una imatge d'un alumne) només embruten
`platform-gitops/apps/`, deixant intacte l'historial d'Ansible i de la
documentació.
* **Documentació viva:** qualsevol canvi d'arquitectura o configuració a
`platform-infra` s'actualitza dins del mateix *Pull Request* o *commit*
que els fitxers de `docs/`.

---

## 5. Model de treball per als alumnes

Com que els alumnes no administren la infraestructura ni Kubernetes, el
seu flux de posada en producció s'estandarditza mitjançant un **patró
únic**:

1. **Desenvolupament:** cada grup treballa al seu repositori
`student-<curs>-<projecte>` amb el codi font, un `Containerfile` i un
`Jenkinsfile` (que pot reutilitzar la `jenkins-shared-lib`).
2. **Integració contínua (CI):** Jenkins compila la imatge de
contenidor, executa l'anàlisi de qualitat amb **SonarQube** i publica
l'artefacte al registre privat de **Nexus**.
3. **Desplegament continu (GitOps):** el *pipeline* actualitza el *tag*
de la nova imatge al fitxer `values.yaml` del projecte dins de
`platform-gitops/apps/`.
4. **Plantilla Helm d'ArgoCD:** ArgoCD detecta el canvi mitjançant un
`ApplicationSet` i renderitza el *chart* plantilla `charts/student-app/`
(amb `Deployment`, `Service`, `Ingress`, `LimitRange` i opcions de
BD/variables d'entorn), sense que l'alumne hagi d'escriure manifestos de
Kubernetes lliures.

---

## 6. Operació permanent i higiene anual (Day 2)

El fet de mantenir la plataforma aixecada curs rere curs exigeix
disciplina en tres àmbits per evitar la degradació dels discs i la memòria:

1. **Còpies de seguretat fora dels servidors (RAID1 no és un *backup*):**
    * Automatitzar via Ansible tasques periòdiques de còpia externa per a:
      * `etcd` del clúster de Kubernetes.
      * Base de dades de **SonarQube**.
      * Repositoris i configuració de **Nexus**.
      * Configuració i artefactes crítics de **Jenkins**.
      * Bases de dades persistents dels projectes d'alumnes que el
centre vulgui conservar.
2. **Polítiques de retenció i quotes:**
    * Establir `ResourceQuota` i `LimitRange` obligatoris a cada
*namespace* d'alumne.
    * Configurar retenció màxima de dades a **Prometheus** i **Loki**
adequada a la capacitat dels SSDs.
    * Activar tasques de neteja (*cleanup policies*) a **Nexus** per
eliminar imatges antigues o sense ús, i arxivar/esborrar projectes
obsolets a **SonarQube**.
3. **Procediment de tancament de curs:**
    * Al final de cada curs acadèmic, fer una còpia final dels projectes
destacats i retirar les aplicacions obsoletes amb un `git rm` sobre
`platform-gitops/apps/<curs-antic>/`, permetent que ArgoCD netegi els
recursos del clúster de forma controlada i segura.

On 12/17/26 1:29 PM, David García De Mercado wrote:
> # Ubuntu Server Installation Guide (RAID-1 Mirror)
>
> This document summarizes the OS installation process and storage
> options for the **HPE ProLiant ML10 Gen9** servers used in our
> two-node upstream Kubernetes cluster (control plane and worker).
>
> ## Overview & Design Decisions
>
> * **OS:** Ubuntu Server LTS (headless minimal install)
> * **Storage Redundancy:** Linux software RAID-1 (`mdadm`) across two
> identical SSDs
> * **Boot Mode:** UEFI (dual-disk EFI failover)
> * **Filesystem:** Direct `ext4` on `md0` mounted at `/`
> * **Swap:** Disabled (required by upstream Kubernetes / `kubeadm`)
> * **Encryption:** Disabled (allows unattended reboots after power
> outages)
>
> ---
>
> ## 1. Pre-Installation BIOS Checks (HPE ProLiant ML10 Gen9)
>
> 1. Power on the server and press `DEL` or `ESC` to enter BIOS.
> 2. Navigate to **Advanced → SATA configuration → SATA mode selection**:
>    * Set to **AHCI mode** (do not use Intel RST / RAID mode so Linux
> `mdadm` manages the mirror natively).
> 3. Navigate to **Advanced → CSM configuration**:
>    * Set **CSM support** to **Disabled** (forces UEFI boot mode).
> 4. Save and exit (`F4`).
>
> ---
>
> ## 2. Ubuntu Server Installer Options Summary
>
> | Installer Option | Selected Value | Reason |
> | :--- | :--- | :--- |
> | **Storage configuration** | **Custom storage layout** | Guided modes
> only support single-disk installs without mirroring. |
> | **RAID level** | **1 (mirrored)** (`md0`) | Protects the OS and
> `etcd` against a single SSD failure. |
> | **Filesystem layout** | **Direct `ext4` on `md0`** | Minimizes
> overhead and I/O layers between `etcd` and the SSDs (no LVM). |
> | **Separate `/boot` array** | **No** (`/` only on `md0`) | UEFI +
> GRUB2 boots cleanly with `/boot` inside `md0`. |
> | **Encryption (LUKS)** | **Off** | Avoids blocking on a manual
> console passphrase after reboots. |
> | **Swap partition** | **None** | Upstream Kubernetes requires swap to
> be disabled. |
>
> ---
>
> ## 3. Step-by-Step Storage Layout (Subiquity)
>
> > **Warning:** Reformatting and confirming the storage summary
> permanently erases all existing data on both SSDs. Verify that no USB
> installer or backup HDD is selected.
>
> 1. **Select Custom Layout:**
>    On the *Guided storage configuration* screen, select **Custom
> storage layout** and press **Done**.
> 2. **Clear Existing Partitions (if present):**
>    Under **AVAILABLE DEVICES**, if either SSD has existing partitions,
> select the disk, press `Enter`, and choose **Reformat** on both SSDs.
> 3. **Configure Dual Boot Devices (UEFI Failover):**
>    * Highlight the first SSD → **Use As Boot Device**.
>    * Highlight the second SSD → **Add As Another Boot Device**.
>    * This creates an EFI System Partition (`/boot/efi`) on both SSDs
> so the host can boot even if either drive fails.
> 4. **Create Matching Member Partitions:**
>    * Select the **free space** on SSD 1 → **Add GPT Partition**.
>    * Leave **Size** blank (uses all remaining space), set **Format**
> to **Leave unformatted**, and select **Create**.
>    * Repeat on the **free space** of SSD 2.
>    * *(If the two SSDs differ slightly in capacity, manually enter the
> smaller SSD's remaining GB size for both.)*
> 5. **Create the RAID-1 Array:**
>    * Select **Create software RAID (md)**.
>    * Keep **Name** as `md0`.
>    * Set **RAID level** to **1 (mirrored)**.
>    * Select **both unformatted partitions** created in step 4.
>    * Choose **Create**.
> 6. **Format and Mount `md0`:**
>    * Select `md0` under **AVAILABLE DEVICES** → **Add GPT Partition**
> (or format `md0` directly).
>    * Leave **Size** blank, set **Format** to **ext4**, set **Mount**
> to `/`, and select **Create**.
>    * Do **not** add a swap partition.
> 7. **Confirm and Install:**
>    * Review **FILE SYSTEM SUMMARY**: confirm `/` is on `md0` (`ext4`),
> both UEFI boot partitions exist, and no swap partition is listed.
>    * Select **Done**, confirm **Continue** on the destructive action
> warning, and finish the OS setup (static IP, SSH enabled, minimal
> packages).
>
> ---
>
> ## 4. Post-Installation Verification
>
> After the first boot, run the following checks:
>
> ```bash
> # 1. Check RAID-1 array state (expect "active raid1" and "[2/2] [UU]")
> cat /proc/mdstat
>
> # 2. Verify detailed status of both member SSDs (expect "active sync")
> sudo mdadm --detail /dev/md0
>
> # 3. Verify swap is disabled (expect empty output)
> swapon --show
>
> # 4. Verify UEFI boot entries for both SSDs
> sudo efibootmgr
>
