## Fonctionnement et Architecture de la 5G
1. Définition de la 5G et caractéristiques principales
La 5G (5e génération de standards pour la téléphonie mobile) succède à la 4G LTE. Contrairement aux générations précédentes conçues principalement pour les appels vocaux et l'Internet mobile classique, la 5G est une infrastructure polyvalente pensée pour connecter à la fois les utilisateurs humains, les objets connectés et les systèmes industriels critiques avec une très grande fiabilité.
Les trois grands profils de service (normalisés par l'UIT)
eMBB (Enhanced Mobile Broadband) : Haut débit mobile amélioré offrant des débits descendants très élevés (jusqu'à plusieurs gigabits par seconde) pour le streaming 4K/8K et la réalité virtuelle.
URLLC (Ultra-Reliable Low-Latency Communications) : Communications ultra-fiables à très faible latence (de l'ordre de 1 ms dans les conditions idéales), indispensables pour les véhicules autonomes ou la télémédecine.
mMTC (Massive Machine-Type Communications) : Connectivité massive permettant de relier jusqu'à un million d'objets connectés (IoT) par kilomètre carré tout en préservant leur autonomie énergétique.
Caractéristiques principales comparées à la 4G
Caractéristique	4G LTE	5G (Objectifs théoriques)
Débit maximal descendant	Environ 1 Gbit/s	Jusqu'à 10 – 20 Gbit/s
Latence (temps de réponse)	30 à 50 ms	1 à 5 ms (URLLC)
Densité de connexions	~100 000 appareils / km²	Jusqu'à 1 000 000 appareils / km²
Efficacité énergétique	Standard	Optimisée (mise en veille rapide des antennes)


## 2. Architecture Globale : UE, gNodeB et 5G Core
L'architecture 5G repose sur une séparation claire entre le réseau d'accès radio (NG-RAN) et le cœur de réseau entièrement virtualisé et orienté services (SBA : Service-Based Architecture).
UE (User Equipment) : Il s'agit du terminal de l'utilisateur final : smartphone, tablette, modem 5G, capteur IoT ou véhicule connecté. Il contient une carte SIM/eSIM (USIM) pour l'authentification et établit la liaison radio avec la station de base la plus proche.
dl'eNodeB de la 4G. Le gNodeB gère les transmissions radio (interface NR - New Radio), le partage des ressources spectrales, le handover (transfert d'appel/données lors d'un déplacement) et sert de pont entre l'UE et le cœur du réseau.
5G Core (5GC — Cœur du réseau) : C'est le cerveau du réseau. Il adopte une séparation stricte entre le plan de contrôle (Control Plane) et le plan utilisateur (User Plane) : l'AMF (Access and Mobility Management Function) gère la connexion et la mobilité des terminaux, la SMF (Session Management Function) administre les sessions de données et les adresses IP, l'UDM stocke les profils des abonnés, et l'UPF (User Plane Function) achemine concrètement les paquets de données vers Internet (Data Network).
