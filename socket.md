## **1. Introduction générale**

En informatique, les programmes échangent souvent des informations entre eux, que ce soit sur une même machine ou à travers un réseau comme Internet. Pour rendre ces échanges possibles, les systèmes d’exploitation utilisent un mécanisme appelé *socket*.

Un *socket* est une sorte de canal de communication entre deux programmes. On peut le comparer à une ligne téléphonique : l’un envoie des messages, l’autre les reçoit, tant que la connexion reste ouverte.

Les sockets sont présents partout : lorsque l’on navigue sur le web, regarde une vidéo ou envoie un message, ils permettent à notre appareil de communiquer avec des serveurs distants.

On distingue principalement deux types :

* Les **sockets UNIX**, utilisés pour communiquer entre processus sur la même machine.
* Les **sockets réseau**, utilisés pour échanger entre ordinateurs via une adresse IP et un port.

Ce document expliquera simplement le fonctionnement des sockets, leurs différences et leurs usages, afin de mieux comprendre comment les programmes communiquent entre eux.

## **2. Concepts de base des communications réseau**

La communication réseau est au cœur du fonctionnement d’Internet et des systèmes connectés. Lorsqu’un ordinateur envoie un message à un autre, il faut un langage commun et des règles précises pour que l’information soit transmise sans erreur. Ces règles sont définies par ce qu’on appelle des **protocoles de communication**.

#### **2.1. Qu’est-ce qu’une communication réseau ?**

Une communication réseau correspond à l’échange d’informations entre deux machines reliées par un support (câble, Wi-Fi, fibre optique, etc.).
Chaque message est découpé en petits morceaux appelés **paquets**, qui voyagent à travers le réseau pour atteindre leur destination.


#### **2.2. Le modèle OSI et le modèle TCP/IP**

Pour organiser ces communications, les ingénieurs ont conçu des modèles en **couches**, qui séparent les différentes fonctions nécessaires à l’échange de données.

######  Le modèle OSI (Open Systems Interconnection)

Le **modèle OSI** comporte **7 couches**, chacune jouant un rôle spécifique.
Voici une vue simplifiée :

| Couche | Nom                | Rôle principal                                            |
| :----: | :----------------- | :-------------------------------------------------------- |
|    7   | Application        | Interface avec le logiciel (navigateur, messagerie, etc.) |
|    6   | Présentation       | Formatage, chiffrement, compression des données           |
|    5   | Session            | Ouverture et maintien de la session de communication      |
|    4   | Transport          | Fiabilité de la transmission (TCP/UDP)                    |
|    3   | Réseau             | Acheminement des paquets (adresse IP)                     |
|    2   | Liaison de données | Transmission d’images de trame sur le réseau local        |
|    1   | Physique           | Transmission électrique ou optique des bits               |

Pour représenter visuellement cette hiérarchie:
![OSI](OSI.png "Modèle OSI")

Chaque couche communique uniquement avec celle située juste au-dessus ou au-dessous d’elle.
Ainsi, le navigateur (couche Application) ne s’occupe pas de savoir comment les bits sont envoyés dans les câbles : cela relève de la couche Physique.

###### Le modèle TCP/IP

Dans la pratique, Internet utilise un modèle plus simple, le **modèle TCP/IP**, composé de **4 couches** principales :

| Couche | Équivalent OSI | Exemple de protocole |
| :----: | :------------- | :------------------- |
|    4   | Application    | HTTP, FTP, DNS       |
|    3   | Transport      | TCP, UDP             |
|    2   | Internet       | IP, ICMP             |
|    1   | Accès réseau   | Ethernet, Wi-Fi      |

On peut dire que le modèle TCP/IP est une version simplifiée et pragmatique du modèle OSI.

![OSI and TCP](OSI_and_TCP.png "Comparaison OSI et TCP")
---

#### **2.3. Le modèle client–serveur**

La plupart des communications réseau suivent une logique **client–serveur**.
Le **client** est le programme qui envoie une demande, tandis que le **serveur** est celui qui attend et répond à ces demandes.

Un bon exemple est le fonctionnement d’un navigateur web :

* Le navigateur (client) demande une page web.
* Le serveur (hébergé sur un site) lui renvoie la réponse.

Voici un schéma Mermaid simple pour l’illustrer :

```mermaid
sequenceDiagram
    participant Client as Navigateur (Client)
    participant Serveur as Serveur Web

    Client->>Serveur: Requête HTTP (GET /index.html)
    Serveur-->>Client: Réponse HTTP (Page web)
```

Ce modèle est utilisé partout : applications web, messageries, jeux en ligne, etc.
Cependant, d’autres modèles existent, comme le **pair-à-pair (P2P)**, où chaque machine joue à la fois le rôle de client et de serveur (ex : BitTorrent).


#### **2.4. Adressage réseau**

Pour que les ordinateurs puissent se retrouver dans le réseau, chacun possède une **adresse IP** (Internet Protocol).
C’est un peu l’équivalent d’une adresse postale : elle indique où envoyer les données.

Exemple d’adresse IPv4 : `192.168.1.12`
Exemple d’adresse IPv6 : `2001:0db8:85a3:0000:0000:8a2e:0370:7334`

Chaque machine possède également plusieurs **ports**, identifiés par des numéros (de 0 à 65535), qui permettent de distinguer les différents services en cours d’exécution.
Par exemple :

* Le port **80** correspond au protocole **HTTP** (web non sécurisé)
* Le port **443** correspond au protocole **HTTPS** (web sécurisé)


#### **2.5. Synthèse visuelle**

Voici une vue d’ensemble du processus complet d’une communication client–serveur sur Internet :

```mermaid
graph LR
    A[Client: Navigateur] -- Requête HTTP --> B((Internet))
    B -- Routage IP --> C[Serveur Web]
    C -- Réponse (Page HTML) --> B
    B -- Transmission --> A
```

Ce schéma montre que les données voyagent depuis le client vers le serveur en suivant les couches du modèle TCP/IP, puis remontent dans l’autre sens avec la réponse.


#### **2.6. Conclusion de la partie**

Les communications réseau reposent donc sur des modèles hiérarchiques clairs (OSI, TCP/IP), des adresses uniques (IP), et une logique d’échange (client–serveur).
Ces principes sont essentiels pour comprendre le rôle des *sockets*, qui servent précisément à établir et gérer ces connexions entre programmes.

La partie suivante expliquera ce qu’est un **socket** en détail, et comment il s’intègre dans ce mécanisme de communication.


## **3. Présentation des sockets**

Les sockets représentent le mécanisme de base permettant la communication entre deux entités logicielles. Ils constituent une interface standardisée offerte par le système d’exploitation pour établir, gérer et fermer une connexion entre deux processus, qu’ils se trouvent sur la même machine ou sur des machines différentes reliées par un réseau.


#### **3.1. Définition**

Un socket peut être défini comme une extrémité d’un canal de communication. Il permet à un programme d’envoyer et de recevoir des données à travers le réseau.
Chaque socket est associé à un **type de protocole**, une **adresse IP** (ou un chemin dans le cas des sockets UNIX), et un **numéro de port**.

La communication via sockets suit généralement un modèle **client–serveur** : un processus serveur crée un socket, écoute les demandes entrantes, tandis qu’un processus client crée un autre socket pour initier la connexion.

```mermaid
graph LR
    A[Client Socket] <--> B[Serveur Socket]
    B:::srv
    classDef srv fill:##f0f8ff,stroke:##555,stroke-width:1px;
```


#### **3.2. Historique et rôle dans les systèmes UNIX**

Les sockets ont été introduits au début des années 1980 avec la famille de systèmes UNIX BSD (Berkeley Software Distribution). Leur objectif était de fournir une interface commune de communication entre processus, indépendamment du support utilisé : réseau local, Internet ou simple communication interne.
Aujourd’hui, cette API de sockets est devenue un standard, reprise dans la plupart des systèmes modernes (Linux, Windows, macOS).


#### **3.3. Types de sockets**

Les sockets se distinguent principalement selon la nature du service qu’ils offrent. Les plus courants sont :

| Type              | Nom constant  | Description                                                                                               |
| :---------------- | :------------ | :-------------------------------------------------------------------------------------------------------- |
| Socket de flux    | `SOCK_STREAM` | Fournit un canal de communication orienté connexion et fiable. Utilise généralement le protocole **TCP**. |
| Socket datagramme | `SOCK_DGRAM`  | Permet un échange de messages indépendants sans connexion. Utilise généralement le protocole **UDP**.     |
| Socket brute      | `SOCK_RAW`    | Donne accès direct aux couches basses du réseau. Utilisée pour des outils comme `ping` ou `traceroute`.   |



#### **3.4. Familles de protocoles**

Les sockets appartiennent à des **familles d’adressage**, qui définissent la manière dont les processus s’identifient et se connectent :

| Famille    | Constante | Domaine d’utilisation                                    |
| :--------- | :-------- | :------------------------------------------------------- |
| `AF_INET`  | IPv4      | Communication sur un réseau utilisant IPv4               |
| `AF_INET6` | IPv6      | Communication sur un réseau utilisant IPv6               |
| `AF_UNIX`  | UNIX      | Communication locale entre processus sur la même machine |

Les sockets de type **UNIX** se basent sur des fichiers spéciaux stockés dans le système (souvent dans `/tmp` ou `/var/run`), tandis que les sockets réseau utilisent des adresses IP et des ports.


#### **3.5. Cycle de vie d’un socket**

Le fonctionnement d’un socket suit plusieurs étapes précises, aussi bien du côté client que du côté serveur.

###### **Côté serveur :**

1. **Création du socket** : le serveur crée un socket à l’aide de la fonction `socket()`.
2. **Association (bind)** : le socket est lié à une adresse et un port ou un chemin de fichier.
3. **Écoute (listen)** : le serveur se met en attente de connexions entrantes.
4. **Acceptation (accept)** : lorsqu’un client se connecte, le serveur accepte la connexion.
5. **Communication (send/recv)** : échange de données entre client et serveur.
6. **Fermeture (close)** : les sockets sont fermés à la fin de la communication.

###### **Côté client :**

1. **Création du socket.**
2. **Connexion (connect)** au serveur.
3. **Échange de données.**
4. **Fermeture du socket.**

```mermaid
sequenceDiagram
    participant S as Serveur
    participant C as Client
    S->>S: socket()
    S->>S: bind()
    S->>S: listen()
    C->>S: connect()
    S->>S: accept()
    C->>S: send()
    S->>C: recv()
    C->>S: close()
    S->>S: close()
```

---

#### **3.6. Représentation graphique du cycle complet**

```mermaid
graph LR
    subgraph Serveur
    A1(Création)
    A2(Bind)
    A3(Listen)
    A4(Accept)
    end
    subgraph Client
    B1(Création)
    B2(Connect)
    end
    subgraph Communication
    C1(Échange de données)
    end
    subgraph Fermeture
    D1(Fermeture client)
    D2(Fermeture serveur)
    end
    A4 --> C1
    B2 --> C1
    C1 --> D1
    C1 --> D2
```

#### **3.7. Notion de port et d’adresse**

Chaque socket réseau est associé à une **adresse IP** et à un **numéro de port**.
L’adresse identifie la machine sur le réseau, tandis que le port identifie l’application au sein de cette machine.
Par exemple :

* `192.168.0.5:80` désigne le serveur web (port 80) sur la machine 192.168.0.5.
* `127.0.0.1:5432` correspond souvent à un service local comme PostgreSQL.

Cette combinaison unique permet au système d’orienter correctement les paquets vers le bon processus.

```mermaid
graph TD
    A[Machine 1<br/>192.168.0.5] -->|Port 80| B[Serveur Web]
    A -->|Port 5432| C[Base de données]
    D[Machine 2<br/>192.168.0.10] -->|Port aléatoire 54000| A
```

#### **3.8. Communication orientée flux et non orientée**

Les sockets peuvent fonctionner selon deux modes principaux :

* **Orienté flux (TCP)** : la communication est continue, fiable et ordonnée. Si un message est perdu, il est retransmis. Ce mode convient aux échanges nécessitant la cohérence des données (web, transfert de fichiers, etc.).
* **Non orienté flux (UDP)** : la communication est rapide mais sans garantie de livraison. Chaque message est indépendant. Ce mode est utilisé pour la vidéo en direct, les jeux en ligne ou la voix sur IP.

```mermaid
graph LR
    A[TCP] -->|Connexion stable| B[Fiabilité + ordre]
    C[UDP] -->|Connexion directe| D[Rapide mais non fiable]
```


#### **3.9. Avantages et limites**

| Aspect        | Sockets UNIX                        | Sockets réseau                     |
| :------------ | :---------------------------------- | :--------------------------------- |
| Portée        | Locale (même machine)               | Réseau (entre machines)            |
| Vitesse       | Très rapide                         | Dépend de la qualité du réseau     |
| Sécurité      | Permissions système                 | Nécessite chiffrement (SSL/TLS)    |
| Usage typique | Communication entre services locaux | Applications web, messagerie, etc. |


#### **3.10. Conclusion de la partie**

Les sockets constituent un outil universel de communication entre processus. Ils fournissent une interface homogène pour échanger des données, indépendamment du protocole ou du type de réseau utilisé.
Cette abstraction a permis le développement de la majorité des services Internet et des systèmes distribués actuels.


## **4. Les sockets UNIX (communications locales)**

Les *sockets UNIX* constituent un mécanisme de communication inter-processus (IPC, *Inter-Process Communication*) utilisé lorsque deux programmes s’exécutent sur la même machine. Contrairement aux sockets réseau, ils n’impliquent ni adresses IP ni ports : la communication se fait entièrement à travers le système de fichiers, en utilisant un fichier spécial comme point d’échange.

#### **4.1. Principe général**

Une socket UNIX se comporte comme un canal de données reliant deux programmes. Lorsqu’un processus crée une socket UNIX, le système d’exploitation lui associe un fichier — souvent stocké dans le répertoire `/tmp` ou `/var/run` — qui sert de point de rendez-vous.

Un second processus peut alors se connecter à ce fichier pour échanger directement des données avec le premier, sans passer par aucune interface réseau.

Cette proximité rend la communication extrêmement rapide, car les échanges ne quittent jamais la mémoire locale du système. Il n’y a donc ni transmission de paquets sur le réseau ni surcoût lié à la gestion d’adresses IP.


#### **4.2. Différence avec les sockets réseau**

Bien que leur interface de programmation soit presque identique, les sockets UNIX se distinguent par leur domaine d’adressage.
Les sockets réseau utilisent la famille `AF_INET` (ou `AF_INET6`) et identifient les pairs par une adresse IP et un port.
Les sockets UNIX, elles, appartiennent à la famille `AF_UNIX` et identifient les processus par un **chemin de fichier** dans le système local.

Cette distinction entraîne plusieurs conséquences :

* Les sockets UNIX sont plus rapides car elles évitent la pile réseau.
* Elles sont limitées à la machine locale : aucune communication distante n’est possible.
* Elles peuvent tirer parti des permissions du système de fichiers pour contrôler l’accès et renforcer la sécurité.


#### **4.3. Structure d’une socket UNIX**

Dans les langages bas niveau comme C, la socket UNIX est définie par une structure appelée `sockaddr_un`.
Elle contient deux éléments principaux :

* `sun_family` : indique qu’il s’agit d’un socket UNIX (valeur `AF_UNIX`) ;
* `sun_path` : représente le chemin du fichier associé à la socket (par exemple `/tmp/socket_service`).


Le fichier correspondant apparaît dans le système dès que le serveur crée la socket et exécute l’instruction `bind()`.
Si le processus se termine sans supprimer ce fichier, celui-ci peut persister dans `/tmp`, provoquant parfois des erreurs lors du redémarrage du service.

#### **4.4. Étapes de communication entre processus**

Le dialogue entre deux processus via des sockets UNIX suit un enchaînement bien défini, similaire à celui des sockets réseau, mais limité à la machine locale.

###### **Côté serveur**

1. **Création du socket** : le serveur crée une socket avec `socket(AF_UNIX, SOCK_STREAM, 0)`.
2. **Association (bind)** : il lie cette socket à un chemin de fichier.
3. **Écoute (listen)** : il se met en attente d’un client.
4. **Acceptation (accept)** : dès qu’un client tente de se connecter, la communication s’établit.
5. **Échange de données** : le serveur et le client peuvent s’envoyer des messages.
6. **Fermeture et suppression du fichier** : une fois terminé, le serveur ferme la socket et supprime le fichier du système.

###### **Côté client**

1. **Création du socket.**
2. **Connexion (connect)** au chemin indiqué par le serveur.
3. **Transmission des données.**
4. **Fermeture du socket.**

```mermaid
sequenceDiagram
    participant S as Serveur
    participant F as Fichier Socket (/tmp/app.sock)
    participant C as Client

    S->>F: socket() + bind()
    S->>S: listen()
    C->>F: connect()
    S->>C: accept()
    C->>S: send() : message
    S->>C: recv() : réponse
    C-->>S: close()
    S-->>S: close() + unlink()
```


#### **4.5. Exemple conceptuel de fonctionnement**

Supposons une application qui gère les requêtes locales d’un service système, comme un démon (processus en arrière-plan).
Le démon crée un socket UNIX `/var/run/service.sock`.
Lorsqu’un autre programme souhaite interagir avec lui, il ouvre ce même fichier et lui envoie des commandes.
Le démon lit ces commandes, les exécute et renvoie la réponse par la même connexion.

Ce modèle est largement utilisé dans les systèmes UNIX/Linux pour la communication entre services :

* **Systemd** gère ses unités à l’aide de sockets UNIX ;
* **Docker** expose son API locale via `/var/run/docker.sock` ;
* **PostgreSQL** permet aux clients locaux de se connecter sans TCP/IP grâce à `/tmp/.s.PGSQL.5432`.

#### **4.6. Illustration du dialogue interne**

```mermaid
graph TD
    A[Application cliente] -->|Requête locale| B["/var/run/service.sock"]
    B -->|Réponse| C[Démon système]
    classDef sock fill:##f9f9f9,stroke:##333,stroke-width:1px;
    class B sock;

```

Ce schéma illustre une communication purement interne au système, sans aucune donnée circulant sur le réseau.

#### **4.7. Avantages et limites**

Les sockets UNIX présentent plusieurs avantages, mais aussi certaines limites selon le contexte d’utilisation.

| **Aspect**              | **Avantages**                                                                                              | **Limites**                                                               |
| :---------------------- | :--------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------ |
| **Performance**         | Communication très rapide, car les échanges se font directement en mémoire sans passer par la pile réseau. | Non adaptée aux communications entre machines.                            |
| **Sécurité**            | Contrôle d’accès via les permissions du système de fichiers.                                               | Vulnérable si le fichier socket reste accessible à tous les utilisateurs. |
| **Simplicité**          | Adresse définie par un simple chemin de fichier, sans gestion d’IP ou de port.                             | Dépendance au système de fichiers local (risque de fichiers résiduels).   |
| **Utilisation typique** | Idéale pour la communication entre services locaux (ex. Docker, PostgreSQL, Systemd).                      | Non portable vers des environnements distribués.                          |


#### **4.8. Schéma récapitulatif**

```mermaid
graph LR
    subgraph Machine_Locale
    A[Processus Client] -->|Connexion locale| B["/tmp/socket_unix"]
    B --> C[Processus Serveur]
    end

```

#### **4.9. Conclusion de la partie**

Les sockets UNIX constituent une solution privilégiée pour la communication inter-processus rapide et sécurisée au sein d’un même système.
Elles éliminent la complexité liée au réseau et offrent une interface homogène avec les sockets TCP/IP.
Ce modèle de communication est devenu un pilier des systèmes UNIX modernes et reste largement utilisé pour les services internes, la gestion des démons et la coordination des processus.

## **5. Les sockets réseau**

Les *sockets réseau* constituent le fondement de la communication entre ordinateurs connectés à un réseau.
Elles permettent à deux programmes, situés sur des machines distinctes, d’échanger des données de manière structurée grâce à des adresses IP et des ports.
Ce mécanisme est à la base de la quasi-totalité des services Internet : navigation web, messagerie, transfert de fichiers, jeux en ligne, etc.


#### **5.1. Principe général**

Une socket réseau relie deux applications à travers un réseau en utilisant une **adresse IP** (qui identifie la machine) et un **numéro de port** (qui identifie le service ou l’application sur cette machine).
Lorsque deux sockets sont connectées, elles forment un canal de communication bidirectionnel : l’une agit en tant que client, l’autre en tant que serveur.

 ![client_server.png](client_server.png "Titre de l'image")


#### **5.2. Domaines d’adressage**

Les sockets réseau se basent sur deux familles principales :

* **AF_INET** : pour la communication utilisant le protocole IPv4.
* **AF_INET6** : pour la communication sur IPv6.

Chaque socket est donc identifiée par un couple `(adresse IP, port)`.
Exemples :

* `192.168.0.10:8080` → application HTTP locale sur IPv4.
* `[2001:db8::1]:443` → serveur HTTPS sur IPv6.

Cette structuration garantit que plusieurs services peuvent coexister sur une même machine, chacun étant lié à un port différent.


#### **5.3. Les protocoles de transport : TCP et UDP**

Les sockets réseau s’appuient sur des protocoles de transport, chargés d’assurer ou non la fiabilité des échanges.

###### **a) TCP – Transmission Control Protocol**

TCP offre une communication fiable, ordonnée et orientée connexion.
Avant tout échange, une connexion doit être établie entre le client et le serveur, un peu comme un appel téléphonique.
Chaque message envoyé est confirmé par un accusé de réception, garantissant qu’aucune donnée ne se perd.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur
    C->>S: SYN (Demande de connexion)
    S->>C: SYN-ACK (Accusé)
    C->>S: ACK (Confirmation)
    C->>S: Envoi des données
    S->>C: Réponse
```

###### **b) UDP – User Datagram Protocol**

UDP fonctionne sans connexion.
Les messages, appelés *datagrammes*, sont envoyés directement sans garantie de réception.
Ce protocole est plus rapide et convient aux applications où la perte de quelques paquets n’est pas critique (streaming, voix sur IP, jeux en ligne).

```mermaid
graph LR
    A[Client] -->|Datagramme 1| B[Serveur]
    A -->|Datagramme 2| B
    A -->|Datagramme 3 - perdu| B
```


#### **5.4. Cycle de vie d’une communication réseau**

Comme pour les sockets UNIX, la communication via sockets réseau suit plusieurs étapes bien définies.

###### **Côté serveur**

1. **Création du socket** : le serveur crée un socket avec `socket(AF_INET, SOCK_STREAM, 0)`.
2. **Association (bind)** : il associe la socket à une adresse IP et un port.
3. **Écoute (listen)** : il se met en attente de connexions entrantes.
4. **Acceptation (accept)** : lorsqu’un client se connecte, le serveur accepte la connexion.
5. **Échange (send/recv)** : les données circulent dans les deux sens.
6. **Fermeture (close)** : la communication est interrompue proprement.

###### **Côté client**

1. **Création du socket.**
2. **Connexion (connect)** au serveur à l’adresse et au port spécifiés.
3. **Transmission et réception de données.**
4. **Fermeture de la connexion.**

```mermaid
sequenceDiagram
    participant S as Serveur
    participant C as Client
    S->>S: socket()
    S->>S: bind()
    S->>S: listen()
    C->>S: connect()
    S->>S: accept()
    C->>S: send()
    S->>C: recv()
    C->>S: close()
    S->>S: close()
```

#### **5.5. Exemple conceptuel : serveur web**

Lorsqu’un navigateur accède à une page web, il ouvre une socket vers le serveur qui héberge le site.
Le serveur web, écoutant sur le port 80 (HTTP) ou 443 (HTTPS), accepte la connexion et renvoie la page demandée.

![Connexion](connexion.png "Connexion")


#### **5.6. Gestion des erreurs et des multiples connexions**

Sur les serveurs réels, il est fréquent de devoir gérer plusieurs connexions simultanément.
Pour cela, différents mécanismes existent :

* `select()` et `poll()` : permettent de surveiller plusieurs sockets en attente d’activité.
* `epoll()` (sous Linux) : gestion efficace d’un grand nombre de connexions simultanées.

Ces fonctions assurent que le serveur reste réactif, même lorsqu’il dessert de nombreux clients à la fois.



#### **5.7. Sécurité et bonnes pratiques**

Les communications réseau exposent les applications à des risques extérieurs : interception, altération, ou attaque.
Plusieurs mesures permettent de limiter ces menaces :

* **Chiffrement** : utilisation de TLS/SSL pour les communications sensibles (HTTPS, SMTPS, SSH).
* **Validation des entrées** : éviter les injections ou dépassements de mémoire.
* **Gestion des erreurs** : fermeture propre des connexions pour éviter les fuites de ressources.
* **Pare-feu et filtrage de ports** : contrôle de l’accès aux services.

 ![SSL.png](SSL.png "Titre de l'image")


#### **5.8. Illustration globale d’un échange réseau**

```text
Client (navigateur)  <──>  Réseau IP  <──>  Serveur (application web)
```

#### **5.9. Avantages et limites**

| **Aspect**           | **Avantages**                                                   | **Limites**                                           |
| :------------------- | :-------------------------------------------------------------- | :---------------------------------------------------- |
| **Portée**           | Communication entre machines sur tout réseau local ou Internet. | Dépend de la qualité et de la latence du réseau.      |
| **Interopérabilité** | Standard universel compatible avec la majorité des systèmes.    | Configuration et sécurité plus complexes à gérer.     |
| **Fiabilité (TCP)**  | Transmission fiable et ordonnée des données.                    | Surcoût de gestion (handshake, vérifications, etc.).  |
| **Rapidité (UDP)**   | Transmission très rapide sans connexion préalable.              | Aucune garantie de livraison ou d’ordre des messages. |


#### **5.10. Conclusion de la partie**

Les sockets réseau constituent la base technique de toutes les communications sur Internet.
Elles permettent aux applications de s’échanger des données de manière structurée et standardisée, en s’appuyant sur les protocoles TCP et UDP.
Elles forment ainsi le lien essentiel entre le logiciel et le réseau, garantissant l’interopérabilité entre systèmes et la robustesse des communications à grande échelle.

## **6. Comparaison et cas d’usage**

Les sockets UNIX et les sockets réseau partagent la même interface de programmation, mais ils répondent à des besoins différents.
Leur distinction repose principalement sur le **champ d’application**, la **performance**, et la **portée** de la communication.


#### **6.1. Portée et contexte d’utilisation**

Les sockets UNIX sont conçus pour des communications **locales**, entre processus s’exécutant sur une même machine.
Elles sont rapides et sécurisées, car aucune donnée ne sort de l’ordinateur.
Elles sont donc idéales pour des services internes ou pour des échanges entre composants d’un même système.

Les sockets réseau, à l’inverse, permettent la communication **entre machines** à travers un réseau local ou Internet.
Elles sont indispensables pour les applications web, les services en ligne, et tout système distribué.

```mermaid
graph LR
    subgraph Machine_locale
    A[Processus_1] <--> B[tmp_socket_unix]
    B <--> C[Processus_2]
    end

    subgraph Reseau
    D[Client 192.168.1.10] <--> E[Serveur 192.168.1.20]
    end

```


#### **6.2. Performance et fiabilité**

Les sockets UNIX sont plus rapides car elles ne nécessitent pas de passage par la pile réseau.
Le transfert des données se fait directement en mémoire, avec une latence minimale.
Elles conviennent aux systèmes nécessitant une communication fréquente et légère entre processus (par exemple entre un démon et son client local).

Les sockets réseau, bien que légèrement plus lentes, offrent une **portée globale**.
Grâce aux protocoles TCP et UDP, elles garantissent la **fiabilité** ou la **rapidité** selon les besoins.
Leur conception les rend adaptées aux échanges distribués et aux connexions distantes.


#### **6.3. Sécurité et isolation**

Les sockets UNIX bénéficient de la sécurité du système de fichiers.
Chaque fichier socket hérite des permissions Unix classiques : seul un utilisateur ou un groupe autorisé peut s’y connecter.
Cette approche garantit un haut niveau de confidentialité pour les échanges locaux.

Les sockets réseau, en revanche, sont exposées à des menaces externes (interception, déni de service, intrusion).
Leur sécurité repose donc sur des protocoles de chiffrement tels que **TLS** ou **SSH**, ainsi que sur des mécanismes de filtrage (pare-feu, authentification).

```mermaid
graph LR
    A[Socket UNIX<br>/var/run/service.sock] -->|Permissions système| B[Accès local sécurisé]
    C[Socket réseau<br>TCP/443] -->|Chiffrement TLS| D[Communication Internet sécurisée]
```

🖼️ **Image suggérée :** schéma représentant la différence entre une protection par permissions locales et un chiffrement sur la couche réseau.


#### **6.4. Cas d’usage typiques**

Les deux types de sockets se complètent dans l’architecture des systèmes modernes.

###### **Sockets UNIX**

* Communication interne entre services du système.
* Échange rapide entre une application et son démon.
* API locale de gestion (ex. : `/var/run/docker.sock`, `/tmp/.s.PGSQL.5432`).

###### **Sockets réseau**

* Communication entre clients et serveurs à distance.
* Applications web (HTTP, HTTPS), transfert de fichiers (FTP, SFTP), messagerie (SMTP, IMAP).
* Systèmes distribués et services cloud.

```mermaid
graph TD
    subgraph Exemples
    A[Docker<br>/var/run/docker.sock] --> B[Socket UNIX]
    C[Serveur web<br>Port 443 HTTPS] --> D[Socket réseau]
    E[PostgreSQL local] --> B
    F[Navigateur client] --> D
    end
```


#### **6.5. Choix selon le besoin**

Le choix du type de socket dépend de trois critères principaux :

* **Localisation** : si les processus sont sur la même machine, un socket UNIX est préférable.
* **Performance** : pour des échanges rapides et fréquents, les sockets UNIX offrent une meilleure efficacité.
* **Interopérabilité** : pour des communications entre systèmes ou via Internet, les sockets réseau sont indispensables.

| **Critère** | **Socket UNIX**       | **Socket réseau (TCP/UDP)** |
| :---------- | :-------------------- | :-------------------------- |
| Portée      | Locale (même machine) | Entre machines              |
| Vitesse     | Très élevée           | Moyenne à élevée            |
| Sécurité    | Permissions système   | Chiffrement et pare-feu     |
| Simplicité  | Chemin de fichier     | Adresse IP + port           |
| Exemple     | Docker, PostgreSQL    | Serveur web, SSH            |

---

#### **6.6. Illustration d’un système hybride**

De nombreux logiciels combinent les deux types de sockets : une communication interne par socket UNIX, et une communication externe via TCP/IP.
Cette approche permet de séparer la gestion locale du dialogue distant.

```mermaid
graph TD
    subgraph Machine
    A["Client local"] -->|Socket UNIX| B["Service principal"]
    B -->|Socket TCP - port 443| C["Client distant via Internet"]
    end

```


#### **6.7. Conclusion de la partie**

Les sockets UNIX et les sockets réseau reposent sur la même logique d’échange, mais s’adressent à des environnements différents.
Les premières privilégient la rapidité et la sécurité dans un cadre local, tandis que les secondes assurent la communication à grande échelle.
Leur compréhension conjointe permet de concevoir des systèmes souples, capables de dialoguer efficacement aussi bien à l’intérieur d’une machine que sur l’ensemble du réseau mondial.


## **7. Conclusion**

Les sockets sont au cœur des communications informatiques.
Elles permettent à des programmes, qu’ils soient sur une même machine ou à distance, d’échanger des données de manière structurée et fiable.

Les **sockets UNIX** assurent une communication rapide et sécurisée entre processus locaux, tandis que les **sockets réseau** étendent ce principe à l’échelle d’Internet, grâce aux protocoles **TCP** et **UDP**.

Au-delà de leur aspect technique, les sockets incarnent l’idée d’interopérabilité : elles offrent un langage commun à tous les systèmes, quels que soient leurs environnements.
Les comprendre, c’est saisir le fondement même de la communication numérique moderne.

