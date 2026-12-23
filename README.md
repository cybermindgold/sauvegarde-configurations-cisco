# Sauvegarde et restauration de configurations Cisco

Projet individuel sous Cisco Packet Tracer, module Réseaux avancés, ENSA Tétouan, 2025-2026.

**Objectif :** pouvoir remettre rapidement en service un équipement après une panne ou une erreur.

| Équipement | Adresse |
|---|---|
| Routeur R | 192.168.1.1/24 |
| Poste d'administration | 192.168.1.100/24 |
| Serveur TFTP | 192.168.1.200/24 |

Un commutateur 2960 relie les trois.

## Ce qui est montré

| Opération | Commande |
|---|---|
| Sauvegarde locale | `copy running-config startup-config` |
| Sauvegarde sur le serveur | `copy running-config tftp` |
| Restauration depuis la mémoire locale | `copy startup-config running-config` ou redémarrage |
| Restauration depuis le serveur | `copy tftp running-config` |

## Fichiers

- [rapport.pdf](rapport.pdf) : démarche et captures
- [maquette.pkt](maquette.pkt) : à ouvrir avec Cisco Packet Tracer
- [presentation.pptx](presentation.pptx)

## Limites

- TFTP n'a ni chiffrement ni authentification. En production, préférer SCP.
- Les mots de passe de la maquette sont volontairement simples : ils ne servent qu'à la simulation.
