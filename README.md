# Infrastructure Réseau Service Provider

## 📋 Vue d'ensemble du projet

Ce projet démontre la conception et le déploiement d'un réseau backbone opérateur de nouvelle génération, simulant l'infrastructure d'un FAI (Fournisseur d'Accès Internet) capable de délivrer simultanément des services de connectivité privée de niveau 3 (Routage géré) et de niveau 2 (Extension de LAN) sur une infrastructure physique MPLS mutualisée.

**Concepteur :** Nelson Bandos

### Technologies clés
- **MP-BGP** - Multi-Protocol BGP pour la signalisation VPN
- **MPLS** - Multiprotocol Label Switching pour le transport
- **L3VPN** - Réseaux Privés Virtuels de Niveau 3
- **VPLS** - Virtual Private LAN Service (L2VPN)

---

## 🎯 Objectifs techniques et business

### Convergence des services
Transport de flux hétérogènes (IP VPN et Ethernet VPN) sur un socle MPLS unique, réduisant les coûts d'opération (OPEX).

### Isolation stricte
Garantie d'étanchéité totale entre les clients (Multi-tenancy) grâce à l'utilisation de VRF (L3) et VFI (L2).

### Optimisation des ressources
Implémentation du Traffic Engineering (TE) pour piloter intelligemment les flux critiques sur des chemins garantis, indépendamment du plus court chemin IGP.

---

## 🏗️ Architecture réseau

![Topologie réseau](1.%20Docs/Topologie_sans_adressage.png)

### Rôles des équipements

#### Noyau (P - Provider Core)
Routeurs de transit haute performance (P1, P2) qui commutent les paquets uniquement sur la base des labels MPLS (BGP Free Core).

#### Bordure (PE - Provider Edge)
Points d'entrée du réseau (PE1-PE4) gérant l'intelligence du service, les sessions BGP avec les clients et l'encapsulation VPN.

#### Accès Client (CE - Customer Edge)
Équipements situés chez le client final (CE1-CE4).

### Schéma simplifié
```
[User1-C1] ──── [CE1] ──── [PE1] ────┐
                                      │
[User1-C2] ──── [CE2] ──── [PE2] ────┤
                                      │
                            ┌─────────┴─────────┐
                            │   Réseau Cœur     │
                            │   P1 ←──→ P2      │
                            └─────────┬─────────┘
                                      │
[User2-C1] ──── [CE4] ──── [PE4] ────┤
                                      │
[User2-C2] ──── [CE3] ──── [PE3] ────┘
```

---

## 📊 Plan d'adressage IP

### Réseau cœur (Service Provider)

| Segment | Réseau | Interface source | Interface destination | Description |
|---------|---------|------------------|----------------------|-------------|
| PE1-CE1 | 10.1.2.0/30 | PE1(eth1) | CE1(eth1) | Interco Client 1 (L3) |
| PE1-P1 | 10.2.3.0/30 | PE1(eth2) | P1(eth4) | Backbone Link |
| P1-PE3 | 10.3.4.0/30 | P1(eth2) | PE3(eth1) | Backbone Link |
| PE2-P2 | 10.5.6.0/30 | PE2(eth2) | P2(eth2) | Backbone Link |
| P2-PE4 | 10.6.7.0/30 | P2(eth1) | PE4(eth1) | Backbone Link |
| PE1-P2 | 10.2.6.0/30 | PE1(eth4) | P2(eth4) | Lien croisé (TE Path) |
| PE2-P1 | 10.3.5.0/30 | PE2(eth4) | P1(eth4) | Lien croisé (TE Path) |
| P1-P2 | 7.7.7.0/30 | P1(eth3) | P2(eth5) | Lien inter-cœur |
| PE3-P2 | 10.4.6.0/30 | PE3(eth4) | P2(eth3) | Lien croisé (TE Path) |
| PE4-P1 | 10.3.7.0/30 | PE4(eth2) | P1(eth5) | Lien croisé (TE Path) |

### Réseaux clients

**Client 1 (L3VPN via BGP) :**
- LAN HQ : 192.168.1.0/24 (Passerelle : 192.168.1.1)
- LAN Branch : 192.168.9.0/24 (Passerelle : 192.168.9.1)
- Lien WAN : 10.7.9.0/30

**Client 2 (VPLS L2VPN via OSPF) :**
- LAN HQ : 192.168.5.0/24 (Passerelle : 192.168.5.1)
- LAN Branch : 192.168.8.0/24 (Passerelle : 192.168.8.1)
- WAN PE2-CE2 : 10.5.8.0/30
- WAN PE3-CE3 : 10.4.8.0/30

### Adresses Loopback
- **P1, P2 :** 1.1.1.X/32
- **PE1-PE4 :** 2.2.2.X/32

---

## 🛠️ Pile protocolaire

| Couche | Protocoles/Services | Usage |
|--------|---------------------|-------|
| **Infrastructure physique et liaison (Underlay)** | Ethernet, 802.1Q | Encapsulation standard pour toutes les liaisons inter-routeurs |
| **Routage et signalisation** | IGP : OSPFv2 (Area 0) | Connectivité IP du backbone (Loopbacks & liens physiques) |
| | MPLS LDP | Échange automatique des labels de transport |
| | RSVP-TE | Création de tunnels TE |
| | MP-BGP (Address-Family VPNv4) | Échange des routes clients L3VPN |
| | MP-BGP (Address-Family L2VPN VPLS) | Signalisation des pseudo-wires VPLS |
| **Services clients** | VRF | Isolation du trafic L3VPN (Client 1) |
| | VFI | Instance de commutation virtuelle pour VPLS (Client 2) |
| | OSPF (Client) | Routage LAN |

---

## 🚀 Procédures de mise en œuvre

### Phase 1 : Construction du socle de transport
**Périmètre :** Routeurs du cœur (P1, P2) et de bordure (PE1-PE4)

1. **Initialisation des nœuds :** Démarrer tous les équipements et attribuer les noms d'hôtes
2. **Adressage IP Backbone :** Configurer les adresses IP /30 sur toutes les interfaces physiques
3. **Identité des Routeurs :** Créer et adresser l'interface virtuelle "Loopback 0" sur chaque routeur
4. **Routage Interne (IGP) :** Activer OSPF Area 0 sur toutes les interfaces actives et Loopbacks
   - **✅ Jalon 1 :** Vérifier que chaque routeur peut pinger la Loopback de tous les autres
5. **Activation MPLS (LDP) :** Activer LDP sur toutes les interfaces Core pour l'échange de labels
   - **✅ Jalon 2 :** Vérifier que chaque routeur a établi une session de voisinage LDP

### Phase 2 : Construction d'overlay
**Périmètre :** Routeurs de bordure (PE1-PE4)

1. **Établissement des Sessions BGP :** Configurer une relation iBGP "Full Mesh" entre tous les PE (via Loopback)
2. **Activation des Services VPNv4 :** Activer la famille d'adresse VPNv4 au sein du BGP
3. **Activation des Services VPLS :** Activer la famille d'adresse L2VPN (VPLS) au sein du BGP

### Phase 3 : Provisionnement client 1 (L3VPN)
**Périmètre :** PE1, PE4, CE1, CE4

1. **Création de l'Instance Virtuelle (VRF) :** Sur PE1 et PE4, créer une VRF dédiée au Client 1
2. **Définir RD et RT :** Configurer Route Distinguisher et Route Targets pour import/export
3. **Isolation de l'Interface :** Placer l'interface physique PE-CE dans cette VRF
4. **Routage PE-CE :** Configurer le protocole de routage (BGP, OSPF ou Statique) entre PE et CE
5. **Redistribution MP-BGP :** Vérifier que les routes apprises du CE sont redistribuées dans MP-BGP
   - **✅ Jalon 3 :** Vérifier que la table de routage VRF du PE1 contient les routes du site distant (PE4)

### Phase 4 : Provisionnement client 2 (VPLS)
**Périmètre :** PE2, PE3, CE2, CE3

1. **Création du Circuit Virtuel (VFI) :** Sur PE2 et PE3, configurer l'instance VPLS
2. **Spécifier VPLS ID :** Définir l'ID du VPN (ex: 100) et l'adresse du PE voisin distant
3. **Attachement du Circuit (AC) :** Lier l'interface physique vers le client à l'instance VFI
4. **Configuration Client (CE) :** Sur CE2 et CE3, configurer les IP WAN dans le même sous-réseau
5. **Activer OSPF :** Établir l'adjacence OSPF entre CE2 et CE3
   - **✅ Jalon 4 :** Vérifier que CE2 et CE3 établissent une relation de voisinage OSPF directe

### Phase 5 : Ingénierie de trafic (TE)
**Périmètre :** Routeurs Core et Edge

1. **Activation TE :** Activer les extensions MPLS Traffic Engineering sur l'IGP (OSPF/IS-IS)
2. **Réservation de Ressources :** Configurer RSVP sur les interfaces pour la réservation de bande passante
3. **Création des Tunnels :** Définir les interfaces "Tunnel" sur les PE d'entrée avec chemins explicites
4. **Détournement du Trafic :** Configurer une politique (Static Route ou PBR) pour diriger le trafic dans les tunnels TE

---

## ✅ Critères de validation

- [ ] **Ping Core :** Tous les routeurs P et PE peuvent pinger leurs Loopbacks respectives
- [ ] **Table BGP :** PE1 voit les routes de PE4 via VPNv4 ; PE2 voit PE3 comme voisin L2VPN
- [ ] **Isolation :** Le Client 1 ne peut absolument pas pinger le Client 2
- [ ] **Connectivité L3VPN :** User1 (C1) ping User2 (C1) ; traceroute montre les labels MPLS
- [ ] **Connectivité VPLS :** CE2 et CE3 sont voisins OSPF "FULL" ; User1 (C2) ping User2 (C2)
- [ ] **Traffic Engineering :** Traceroute de PE1 vers PE4 passe par le chemin non-optimal si le tunnel TE est activé

---

## 🔧 Guide de dépannage

### Pannes courantes

| Symptôme | Cause probable | Action corrective |
|----------|----------------|-------------------|
| LDP Neighbor Down | Mismatch MTU, IP non joignable, Router-ID manquant | Vérifier le ping entre interfaces ; vérifier `mpls ldp router-id` |
| BGP State "Idle" | Pas de route vers la Loopback du voisin | Vérifier `show ip route` pour la Loopback du PE distant |
| BGP State "Active" | Problème TCP/Port 179 ou config neighbor incorrecte | Vérifier pare-feu, ACL ou erreur de frappe dans l'IP neighbor |
| Ping user impossible (L3VPN) | Route non apprise dans la VRF | Vérifier `show ip route vrf Client1` ; vérifier import/export Route-Targets |
| VPLS VC "Down" | Pas de LDP entre les PE ou pas de route /32 vers le PE distant | Le VPLS nécessite un tunnel LDP exact vers la loopback ; vérifier `show mpls ldp bindings` |

### Scénario de crise : « Blackhole MPLS »

**Problème :** Le traceroute part mais s'arrête au milieu du backbone  
**Explication :** Le plan de contrôle (BGP) fonctionne, les routeurs PE connaissent la route, mais le plan de données (LDP) est cassé quelque part au milieu (ex: LDP non activé sur un routeur P)  
**Solution :** Faire un `traceroute mpls ipv4` pour voir où le label est "dropé"

### Commandes de diagnostics clés

#### Vérification Underlay
```cisco
show ip ospf neighbor          # Vérifie que l'OSPF est FULL partout
show mpls interfaces           # Vérifie que LDP est activé sur les bonnes interfaces
show mpls ldp neighbor         # Vérifie que les sessions LDP sont établies
traceroute 2.2.2.4 source 2.2.2.1  # Doit montrer des labels MPLS, pas juste des IP
```

#### Vérification Overlay - L3VPN
```cisco
show bgp vpnv4 unicast all summary  # État des sessions BGP
show bgp vpnv4 unicast all          # Voir si les routes clients sont reçues avec les bons labels VPN
show ip route vrf Client1           # Table de routage du client vue par le PE
ping vrf Client1 192.168.9.1        # Test de connectivité depuis le PE
```

#### Vérification Overlay - VPLS
```cisco
show mpls l2transport vc            # Status UP/UP : Tout est bon ; Status DOWN/No Label : Problème LDP
show mpls l2transport vc detail     # Donne la raison précise de l'erreur (MTU, signaling, etc.)
```

---

## ⚠️ Analyse de risques et mitigation

| Risque identifié | Impact | Stratégie d'atténuation |
|------------------|--------|-------------------------|
| Panne double lien P1-P2 | Isolation ("Split Brain") du réseau Core | Ajouter des liens physiques redondants diversifiés géographiquement |
| Surcharge CPU sur PE | Instabilité des sessions BGP/LDP | Implémenter CoPP (Control Plane Policing) pour protéger le processeur des attaques DDoS |
| Boucle de routage VPLS | Tempête de broadcast sur les sites clients | Le VPLS n'a pas de TTL ; limiter le taux de broadcast (Storm Control) sur les interfaces d'accès clients |

---

## 🔮 Feuille de route d'évolution

### Court terme
- **Migration vers SR-MPLS (Segment Routing) :** Remplacer LDP et RSVP-TE par le Segment Routing pour simplifier le plan de contrôle et offrir un Traffic Engineering plus granulaire

### Moyen terme
- **Sécurisation :** Ajouter MACsec sur les liens inter-routeurs pour chiffrer le trafic transitant sur la fibre noire
- **IPv6 :** Déploiement de 6VPE pour offrir des services VPN IPv6 aux clients

### Long terme
- **Automatisation (DevNet) :** Implémentation de l'Infrastructure as Code (IaC) :
  - Ansible pour le déploiement des configurations via des templates Jinja2
  - Une "Source of Truth" (Fichiers YAML) centralisera l'IPAM et les allocations de VLAN/VRF

---

## 🛠️ Outils de réalisation

### Émulateur
- **GNS3** ou **EVE-NG Pro**

### Images recommandées
- Cisco IOSv, IOL, ou CSR1000v (pour le support MPLS/VPLS complet)

### Monitoring
- **Wireshark** pour la capture de paquets MPLS

---

## 📚 Matrice équipement - Protocoles - Interfaces

| Équipement | Rôle | Protocoles hébergés | Interfaces concernées | Note spéciale |
|------------|------|---------------------|----------------------|---------------|
| **P1, P2** | LSR (Core) | OSPF, MPLS LDP, RSVP-TE | Toutes les interfaces vers PE et P | Ne contient aucune route client (BGP Free Core) |
| **PE1, PE4** | LER (Edge) | OSPF, MPLS LDP, MP-BGP, RSVP-TE | Interfaces Core (Vers P) | Connectent le Client 1 |
| **PE1, PE4** | VRF | BGP (IPv4 Unicast), VRF-Lite | Interfaces Edge (Vers CE) | Instance VRF : Client1 |
| **PE2, PE3** | LER (Edge) | OSPF, MPLS LDP, MP-BGP, RSVP-TE | Interfaces Core (Vers P) | Connectent le Client 2 |
| **PE2, PE3** | VPLS | L2VPN VFI, Attachment Circuit | Interfaces Edge (Vers CE) | Pas d'IP sur l'interface vers CE |
| **CE1, CE4** | CPE (L3) | BGP | Uplink (Vers PE) | Doit annoncer le LAN local au PE |
| **CE2, CE3** | CPE (L2) | OSPF (Process ID local) | Uplink (Vers PE) | OSPF traverse le nuage MPLS sans interaction avec le Provider |

---

## 📝 Conventions de nommage

- **Hostname :** ROLE-LOCATION-ID (ex: PE-DC1-01) - Pour ce lab, les noms de la topologie (PE1, P1, etc.) sont conservés
- **RD (Route Distinguisher) L3VPN :** ASN:NN (ex: 65000:1 pour Client 1)
- **RT (Route Target) L3VPN :** ASN:NN (ex: 65000:1 Import/Export)
- **VPLS ID :** 100 (Identifiant global du VPLS Client 2)
- **System AS :** 65000 (Private ASN)

---

## 📄 Licence

Ce projet est fourni tel quel à des fins éducatives et de laboratoire.

---

## 👤 Auteur

**Nelson Bandos**

Pour toute question ou contribution, veuillez ouvrir une issue ou soumettre une pull request.