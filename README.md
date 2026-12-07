# ProxDeploy – Releases

ProxDeploy rollt VMs und LXC-Container auf Proxmox VE aus – per Web-GUI oder CLI. Dieses Repository
enthält nur die **Releases**; der Quellcode wird an anderer Stelle entwickelt.

Jedes Release trägt dieselben Dateien wie auf
[git.wilde-server.de](https://git.wilde-server.de/florian.wilde/proxdeploy/releases):

| Datei | Wofür |
|---|---|
| `installieren.sh` | Einzeiler: lädt, prüft und startet den Installer (ab 1.3.0) |
| `install-lxc.sh`, `im-container.sh` | Installer für einen LXC auf dem Proxmox-Host |
| `proxdeploy-X.Y.Z.tar.gz` | Laufzeit-Paket (Web-GUI und Worker) |
| `proxdeploy-X.Y.Z-<os>-<arch>` | CLI für Linux, macOS und Windows (amd64/arm64) |
| `SHA256SUMS`, `SHA256SUMS.minisig` | Prüfsummen und ihre minisign-Signatur |

## Installation (LXC auf dem Proxmox-Host, amd64)

Als root auf dem Proxmox-Host – ein Befehl (ab 1.3.0):

```bash
bash -c "$(curl -fsSL https://github.com/florianwilde/proxdeploy-releases/releases/latest/download/installieren.sh)"
```

Das Skript lädt das neueste Release, prüft die Prüfsummen (mit installiertem `minisign` auch die
Signatur) und fragt kurz nach Container-ID, Storage, Bridge, VLAN und Adresse. Ohne Fragen:
`… -- --ja`, oder Optionen mitgeben wie `… -- --storage ssd --vlan 5`.

Schritt für Schritt zum Nachprüfen:

```bash
v=1.3.0; basis=https://github.com/florianwilde/proxdeploy-releases/releases/download/v$v
cd "$(mktemp -d)"
for f in install-lxc.sh im-container.sh proxdeploy-$v.tar.gz SHA256SUMS; do curl -fsSLO "$basis/$f"; done
sha256sum -c --ignore-missing SHA256SUMS && chmod +x install-lxc.sh
./install-lxc.sh --paket proxdeploy-$v.tar.gz --url https://proxdeploy.example
```

## Aktualisieren

- **In der Web-GUI** unter **Aktualisierung** (ab 1.2) – Quelle „Gitea“ oder, ab 1.2.1, „GitHub“
  (dieses Repository). Eingespielt wird nur ein Release, dessen `SHA256SUMS` mit dem Schlüssel aus
  dem installierten Paket signiert ist.
- **Per Einzeiler:** wie oben, mit `… -- --aktualisieren <ctid>`.
- **Von Hand:** wie oben laden, dann `./install-lxc.sh --aktualisieren <ctid> --paket proxdeploy-$v.tar.gz`.

## Signatur prüfen

```bash
minisign -Vm SHA256SUMS -P RWRgrVbLChnGi5gtZfz2K051bIFKUs5Pbi35ngx0NaKgZzyEw9AGC7uL
```

Öffentlicher Schlüssel (Kennung `8BC6190ACB56AD60`):

```
untrusted comment: minisign public key 8BC6190ACB56AD60
RWRgrVbLChnGi5gtZfz2K051bIFKUs5Pbi35ngx0NaKgZzyEw9AGC7uL
```
