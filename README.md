# VM Red Hat 7.9 sur Nutanix — Guide Ressources & Extension Disque

> Guide complet d'administration système pour augmenter les ressources (vCPU, RAM, disque) d'une VM Red Hat Enterprise Linux 7.9 hébergée sur Nutanix AHV, et étendre un disque côté OS pas-à-pas.

---

## Table des matières

1. [Prérequis](#1-prérequis)
2. [Augmentation vCPU](#2-augmentation-vcpu)
3. [Augmentation RAM](#3-augmentation-ram)
4. [Augmentation Disque](#4-augmentation-disque)
5. [Procédure : Extension disque côté système](#5-procédure--extension-disque-côté-système)
6. [Bonnes pratiques](#6-bonnes-pratiques)
7. [Commandes de vérification rapide](#7-commandes-de-vérification-rapide)

---

## 1. Prérequis

Avant toute intervention :

- Accès SSH root ou sudo sur la VM
- Snapshot Nutanix de la VM réalisé **avant** toute modification
- La VM peut nécessiter un **arrêt** pour certaines opérations (vCPU/RAM à froid selon config Nutanix)
- Vérifier l'état de santé du système avant de commencer

```bash
# Vérification état système
uname -a
uptime
df -h
free -h
systemctl --failed
```

---

## 2. Augmentation vCPU

### Recommandations & Préconisations

| Cas d'usage | vCPU recommandés | Remarques |
|-------------|-----------------|-----------|
| Serveur applicatif léger | 2–4 vCPU | Minimum recommandé pour RHEL 7.9 |
| Serveur web / middleware | 4–8 vCPU | Nginx, Apache, Tomcat |
| Base de données | 4–16 vCPU | MySQL, PostgreSQL, Oracle |
| Serveur de compilation | 8–16 vCPU | CI/CD, builds lourds |

**Règles Nutanix :**
- Ne pas dépasser le nombre de cores physiques du nœud hôte
- Ratio vCPU/pCPU recommandé : max **4:1** (au-delà, dégradation possible)
- Activer le **hot-add CPU** dans Nutanix avant si on veut éviter un redémarrage
- Privilégier **1 socket × N cores** plutôt que **N sockets × 1 core** pour les licences et la NUMA

### Configuration côté système RHEL 7.9

Après ajout de vCPU depuis Prism (Nutanix), vérifier que le noyau a détecté les nouveaux processeurs :

```bash
# Vérifier le nombre de CPU vus par l'OS
nproc
lscpu

# Vérifier tous les CPU (logiques)
cat /proc/cpuinfo | grep "processor" | wc -l

# Vérifier la topologie NUMA
numactl --hardware
lscpu | grep -E "Socket|Core|Thread|NUMA"
```

**Activation à chaud (si hot-add activé sur Nutanix) :**

```bash
# Lister les CPU et leur état
for cpu in /sys/devices/system/cpu/cpu[0-9]*; do
    echo "$cpu: $(cat $cpu/online 2>/dev/null || echo 'boot CPU')"
done

# Activer un CPU offline (ex: cpu4)
echo 1 > /sys/devices/system/cpu/cpu4/online

# Vérifier que le CPU est bien en ligne
cat /sys/devices/system/cpu/cpu4/online
```

**Vérification de la charge CPU :**

```bash
# Charge globale
top -b -n1 | head -5
mpstat -P ALL 1 3

# Consommation par processus
pidstat -u 5 1
```

**Ajustement de l'ordonnanceur (tuning performance) :**

```bash
# Vérifier le gouverneur CPU actuel
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor 2>/dev/null

# Passer en mode performance (recommandé serveur)
cpupower frequency-set -g performance

# Vérifier tuned profile actif
tuned-adm active

# Appliquer profil throughput-performance (recommandé RHEL serveur)
tuned-adm profile throughput-performance
```

---

## 3. Augmentation RAM

### Recommandations & Préconisations

| Cas d'usage | RAM recommandée | Remarques |
|-------------|----------------|-----------|
| OS seul (minimal) | 2–4 Go | Base RHEL 7.9 |
| Serveur applicatif | 8–16 Go | JVM, Node.js |
| Base de données | 16–64 Go | Dimensionner selon le buffer pool |
| Serveur de virtualisation | 32–128 Go | KVM imbriqué |

**Règles Nutanix :**
- Activer le **Memory Hot-Add** dans les paramètres VM Prism avant modification
- Éviter de sur-allouer : garder une réserve de 10–20% sur le nœud
- RHEL 7.9 supporte le memory hot-add via le bus ACPI

### Configuration côté système RHEL 7.9

Après ajout de RAM depuis Prism (Nutanix) :

```bash
# Vérifier la RAM totale vue par l'OS
free -h
cat /proc/meminfo | head -10

# Vérifier les slots mémoire détectés
dmidecode -t memory | grep -E "Size|Speed|Type|Locator"

# Vérifier les nœuds NUMA et leur mémoire
numastat
numactl --hardware
```

**Activation de la RAM ajoutée à chaud :**

```bash
# Vérifier les blocs mémoire et leur état
ls /sys/devices/system/memory/

# Lister les blocs offline
for mem in /sys/devices/system/memory/memory*; do
    state=$(cat $mem/state)
    if [ "$state" != "online" ]; then
        echo "$mem : $state"
    fi
done

# Activer un bloc mémoire offline (ex: memory256)
echo online > /sys/devices/system/memory/memory256/state

# Script pour activer tous les blocs offline automatiquement
for mem in /sys/devices/system/memory/memory*; do
    [ "$(cat $mem/state)" = "offline" ] && echo online > $mem/state
done
```

**Vérification après activation :**

```bash
# Confirmer la nouvelle taille mémoire
free -h
cat /proc/meminfo | grep MemTotal

# Vérifier l'utilisation mémoire par processus
ps aux --sort=-%mem | head -15

# Vérifier le swap
swapon -s
vmstat -s | grep -E "memory|swap"
```

**Optimisation mémoire (tuning) :**

```bash
# Vérifier les paramètres kernel mémoire
sysctl vm.swappiness
sysctl vm.dirty_ratio

# Recommandé pour serveur : réduire le swap agressif
echo 'vm.swappiness=10' >> /etc/sysctl.conf
echo 'vm.dirty_ratio=15' >> /etc/sysctl.conf
sysctl -p

# Vider les caches si nécessaire (sans impact sur données)
echo 3 > /proc/sys/vm/drop_caches
```

---

## 4. Augmentation Disque

### Recommandations & Préconisations

| Partition | Taille minimale | Recommandé | Remarques |
|-----------|----------------|------------|-----------|
| `/boot` | 500 Mo | 1 Go | Rarement à agrandir |
| `/` (root) | 10 Go | 20–50 Go | Dépend des applications |
| `/var` | 5 Go | 20–100 Go | Logs, Docker, DBs |
| `/home` | 1 Go | Selon usage | Utilisateurs |
| `/tmp` | 1 Go | 2–5 Go | Fichiers temporaires |
| swap | = RAM (si RAM ≤ 8Go) | 2× RAM | Ou fichier swap |

**Règles Nutanix :**
- Toujours ajouter un **nouveau disque virtuel** plutôt que d'agrandir un disque existant quand c'est possible
- Si agrandissement du disque existant : le faire à chaud (SCSI hot-extend supporté par AHV)
- Prendre un **snapshot avant** toute opération disque
- Sur RHEL 7.9, le filesystem par défaut est **XFS** (non réductible, extensible uniquement)

---

## 5. Procédure : Extension disque côté système

> Scénario : Le disque `/dev/sdb` a été agrandi depuis Nutanix Prism (ex: 50 Go → 100 Go) OU un nouveau disque `/dev/sdc` a été ajouté. On étend un volume LVM existant.

### Étape 0 — Snapshot & vérification pré-opération

```bash
# Toujours vérifier l'état avant de commencer
df -h
lsblk
pvs
vgs
lvs
```

### Étape 1 — Identifier les disques disponibles

```bash
# Lister tous les disques et partitions
lsblk

# Voir les détails des disques (taille, type)
fdisk -l

# Identifier le nouveau disque ou l'espace libre
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE

# Si le disque a été étendu à chaud sur Nutanix, forcer le rescan
echo 1 > /sys/class/block/sdb/device/rescan

# Ou rescanner tous les disques SCSI
for host in /sys/class/scsi_host/host*; do
    echo "- - -" > $host/scan
done

# Vérifier que le kernel voit la nouvelle taille
fdisk -l /dev/sdb
```

**Exemple de sortie attendue :**
```
NAME   SIZE TYPE MOUNTPOINT
sda    50G  disk
├─sda1  1G  part /boot
└─sda2  49G part
  ├─rhel-root  45G lvm  /
  └─rhel-swap   4G lvm  [SWAP]
sdb    100G disk          ← nouveau disque ou disque agrandi
```

### Étape 2 — Partitionner le disque (nouveau disque)

> Si le disque est **déjà partitionné et utilisé en LVM**, aller directement à l'**Étape 3b**.

```bash
# Pour un nouveau disque non partitionné (ex: /dev/sdb)
fdisk /dev/sdb
```

**Dans fdisk, séquence de commandes :**
```
Command (m for help): n          ← nouvelle partition
Partition type: p                ← partition primaire
Partition number: 1              ← numéro 1
First sector: [Entrée]           ← valeur par défaut (début)
Last sector: [Entrée]            ← valeur par défaut (fin = tout le disque)

Command (m for help): t          ← changer le type
Hex code: 8e                     ← type Linux LVM

Command (m for help): w          ← écrire et quitter
```

**Vérifier la partition créée :**
```bash
lsblk /dev/sdb
partprobe /dev/sdb   # Informer le kernel de la nouvelle table de partitions
```

### Étape 3a — Créer le Physical Volume (PV) LVM

```bash
# Créer un PV sur la nouvelle partition
pvcreate /dev/sdb1

# Vérifier
pvs
pvdisplay /dev/sdb1
```

**Sortie attendue :**
```
  PV         VG   Fmt  Attr PSize   PFree
  /dev/sda2  rhel lvm2 a--  <49.00g      0
  /dev/sdb1       lvm2 ---  <100.00g <100.00g
```

### Étape 3b — Étendre un PV existant (disque agrandi à chaud)

> Si le disque existant a été agrandi depuis Nutanix (ex: sda2 de 50G à 100G) :

```bash
# Étape critique : étendre la partition d'abord avec parted
parted /dev/sda

(parted) print                    # Voir la disposition actuelle
(parted) resizepart 2 100%        # Étendre la partition 2 jusqu'à la fin du disque
(parted) quit

# Informer le kernel
partprobe /dev/sda

# Étendre le PV pour qu'il prenne en compte l'espace supplémentaire
pvresize /dev/sda2

# Vérifier
pvs
pvdisplay /dev/sda2
```

### Étape 4 — Étendre le Volume Group (VG)

```bash
# Ajouter le nouveau PV au VG existant (ici VG nommé "rhel")
# Lister les VGs disponibles
vgs

# Étendre le VG avec le nouveau PV
vgextend rhel /dev/sdb1

# Vérifier : VFree doit augmenter
vgs
vgdisplay rhel | grep -E "VG Size|Free"
```

**Sortie attendue :**
```
  VG   #PV #LV #SN Attr   VSize    VFree
  rhel   2   2   0 wz--n- 148.99g  99.99g
```

### Étape 5 — Étendre le Logical Volume (LV)

```bash
# Lister les LVs
lvs

# Exemple : étendre le LV root (/dev/rhel/root) de tout l'espace libre
lvextend -l +100%FREE /dev/rhel/root

# OU étendre d'une taille précise (ex: +50 Go)
lvextend -L +50G /dev/rhel/root

# OU définir une taille absolue (ex: 140 Go total)
lvextend -L 140G /dev/rhel/root

# Vérifier
lvs
lvdisplay /dev/rhel/root | grep "LV Size"
```

### Étape 6 — Étendre le système de fichiers

> **RHEL 7.9 utilise XFS par défaut**. XFS ne peut être étendu qu'en ligne (filesystem monté).

#### Cas XFS (défaut RHEL 7.9) :

```bash
# Vérifier le type de filesystem
df -T /
blkid /dev/rhel/root

# Étendre le filesystem XFS (doit être monté)
xfs_growfs /

# OU en spécifiant le device
xfs_growfs /dev/rhel/root

# Vérifier immédiatement
df -h /
```

#### Cas ext4 (si partition non-défaut) :

```bash
# Vérifier le type
blkid /dev/rhel/root

# Étendre ext4
resize2fs /dev/rhel/root

# Vérifier
df -h /
```

### Étape 7 — Vérification finale

```bash
# Vérifier l'espace disque
df -h

# Vérifier la structure LVM complète
pvs
vgs
lvs

# Vérifier la structure des blocs
lsblk

# Vérifier les montages
mount | grep -v "tmpfs\|devtmpfs\|cgroup"

# Vérifier les logs système pour toute erreur
dmesg | tail -20
journalctl -xe --no-pager | tail -30
```

**Exemple de sortie finale attendue :**
```
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/rhel-root  145G   12G  133G   9% /
```

---

## 6. Bonnes pratiques

### Avant toute intervention
1. **Snapshot Nutanix** de la VM (depuis Prism Element ou Central)
2. Prévenir les équipes si la VM est en production
3. Vérifier l'espace disponible sur le datastore Nutanix
4. Documenter l'état initial (`df -h`, `lsblk`, `pvs`, `vgs`, `lvs`)

### Pendant l'intervention
5. Travailler avec `screen` ou `tmux` pour éviter les interruptions SSH
6. Ne jamais réduire un filesystem XFS (irréversible)
7. Toujours `partprobe` après modification de table de partitions
8. Vérifier les résultats après chaque étape avant de continuer

### Après l'intervention
9. Documenter les actions réalisées
10. Vérifier les applications impactées
11. Mettre à jour la CMDB / documentation infrastructure
12. Conserver le snapshot encore 48h avant de le supprimer

### Sécurité LVM
```bash
# Vérifier l'intégrité des métadonnées LVM
vgck rhel
lvchange --resync /dev/rhel/root  # Si nécessaire

# Sauvegarder les métadonnées LVM
vgcfgbackup -f /root/backup-lvm-$(date +%Y%m%d).conf rhel
```

---

## 7. Commandes de vérification rapide

Script de diagnostic complet avant/après intervention :

```bash
#!/bin/bash
echo "========== SYSTEM INFO =========="
uname -a
uptime

echo ""
echo "========== CPU =========="
lscpu | grep -E "^CPU\(s\)|Thread|Core|Socket|NUMA"
nproc

echo ""
echo "========== MEMORY =========="
free -h
cat /proc/meminfo | grep -E "MemTotal|MemFree|MemAvailable|SwapTotal"

echo ""
echo "========== DISK USAGE =========="
df -h

echo ""
echo "========== BLOCK DEVICES =========="
lsblk

echo ""
echo "========== LVM =========="
pvs 2>/dev/null
echo "---"
vgs 2>/dev/null
echo "---"
lvs 2>/dev/null

echo ""
echo "========== FAILED SERVICES =========="
systemctl --failed --no-pager

echo ""
echo "========== RECENT ERRORS =========="
journalctl -p err -n 20 --no-pager
```

---

## Références

- [Red Hat Enterprise Linux 7 — Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/)
- [Red Hat Enterprise Linux 7 — Performance Tuning Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/performance_tuning_guide/)
- [Nutanix AHV Administration Guide](https://portal.nutanix.com/page/documents/details?targetId=AHV-Admin-Guide-v6_7)

---

*Guide rédigé pour Red Hat Enterprise Linux 7.9 sur Nutanix AHV.*
