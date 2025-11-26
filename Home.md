# Troubleshooting DNS

- Auteur(s) :  Dubois Augustin
- Date : 27/11/25
- Usage des IAGs : 

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## 1. Bug Report

- Retour utilisateur : Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  
- Une fois les services DHCP et DNS lancé via les commandes : 
1. DHCP : dhcpd -d
2. DNS : named -g

Le client ne sait pas ping google.com.

<img width="689" height="86" alt="Capture d&#39;écran 2025-11-26 222207" src="https://github.com/user-attachments/assets/b38265f3-3992-4e72-89d2-ede38c83e4b4" />

## 2. Collecte des symptômes

<img width="1068" height="646" alt="Capture d&#39;écran 2025-11-26 224348" src="https://github.com/user-attachments/assets/9bc0abd7-a9ab-4ff9-9cc7-794c21699d73" />


En faisant un ping vers 8.8.8.8, je m'assure que le problème n'est pas un problème de connectivité internet.
C'est en faisant le ping vers google.com que l'on remarque un problème lié au DNS. 

### Liste des outils :

- Wireshark
- ping
- commandes pour les services DHCP et DNS  

## 3. Identification et description du problème 

Le problème est que le serveur DNS n'accepte pas les requêtes du client. C'est probablement dû au fait que les adresses ip ne sont pas configurées de la bonne manière.

<img width="804" height="356" alt="Capture d&#39;écran 2025-11-26 231502" src="https://github.com/user-attachments/assets/ca49743b-6041-41a2-89ed-05e232c01de0" />

En effet, on constate que l'adresse ip réseau 192.168.1.0/24 n'est pas la bonne. L'adresse ip réseau dans lequel se trouve le client est 192.168.0.0/24.

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas
