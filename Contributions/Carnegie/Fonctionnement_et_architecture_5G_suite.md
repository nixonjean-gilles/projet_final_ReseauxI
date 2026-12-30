## 5. Shéma d’architecture et trajet général des communications
Architecture général des communications
De l’équipement utilisateur (UE) jusqu’aux réseau de données externes (Internet/Services)

 ## Explication étape par étape du trajet d'une communication
Étape 1 – Émission par l'UE : Lorsque l'utilisateur ouvre une page web ou envoie un message, le smartphone (UE) convertit les données en signaux radio et les transmet vers l'antenne la plus proche.
Étape 2 – Réception par le gNodeB : Le gNodeB capte le signal via ses antennes Massive MIMO et Beamforming, puis le sépare en deux flux distincts vers le cœur de réseau : la signalisation (interface N2) et les données utilisateur (interface N3).
Étape 3 – Traitement dans le 5G Core : L'AMF et la SMF vérifient l'identité de l'abonné et établissent la session active. Une fois autorisées, les données transitent directement par l'UPF (plan utilisateur) qui assure le routage IP.
Étape 4 – Accès au réseau externe (Data Network) : L'UPF transmet la requête vers Internet ou le serveur cloud (interface N6). La réponse du serveur suit exactement le chemin inverse jusqu'à l'écran de l'utilisateur en quelques millisecondes.
