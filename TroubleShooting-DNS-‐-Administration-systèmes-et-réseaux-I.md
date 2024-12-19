# Nom: Sabaceag Denis , Date: 19/12/2024
  
# Situation 1

## Identification du problème

J'ai utilisé la commande ping google.com depuis l'ordinateur direction des clients pour voir si il a accéss à la connexion.

![image](https://github.com/user-attachments/assets/feffb37e-035b-4367-9815-967dbb28dfaf)

Temporary failure in name resolution donc un problem lié au DNS.

## Collecte des symptomes

J'ai commencé par un nslookup google.com dans la console de direction,et je vois que c'est un problem de récursion de la "Got recursion not available from 192.168.0.2",mais j'ai aussi fait un dig et on trouve l'avertissement "WARNING: recursion requested but not available".

![image](https://github.com/user-attachments/assets/ac2198c2-5ec0-4efb-a519-4e0ddb88b9ac)

## Description du probléme
Si la recursion n'est pas disponible ca veut dire qu'on a le resolver qui est mal configuré. J'ai verifié son fichier de configuration. L'adresse IP du réseau est 192.168.0.0 et donc contraire à celle dans la config (named.conf) du resolver qui est 192.168.1.0 .

![image](https://github.com/user-attachments/assets/a2f9e959-698b-4e57-b0dc-b5a23950a96f)

## Proposition de la solution 
Modifier la config pour qu'elle contient le bon IP du réseau.

![image](https://github.com/user-attachments/assets/5b7539c7-e292-4af8-9213-10e8b1d99ab1)

Maitenant le ping fonctionne et on n'a plus des avertissement dans le dig

![image](https://github.com/user-attachments/assets/8e32fb80-97ba-4e23-9710-aa8003ab9e50)

# Situation 2
## Identification du probléme
Le ping vers google.com depuis direction fonctionne.

![image](https://github.com/user-attachments/assets/d80d2268-db09-4b8a-a217-96a9d5f470cf)

Le ping vers woodytoys.lab ne fonctionne pas!

![image](https://github.com/user-attachments/assets/e8d3a003-199c-44dd-bb42-59fbc2ee54fd)

J'ai essayé de voir avec un dig woodytoys.lab 
![image](https://github.com/user-attachments/assets/7ff6dc22-13f0-4c73-8f42-5ef46443478c)

et j'ai aussi essayé un dig en direction du SOA et on a le "no servers could be reached".

![image](https://github.com/user-attachments/assets/1615123e-9b69-4028-9c93-d7d3b12e1345)

##Collecte des symptomes

En utilisant wireshark sur la connexion entre le switch et le SOA et puis un dig vers le SOA, je trouve que le problem vient des ports qui sont pas accesible

![image](https://github.com/user-attachments/assets/bf63e6c3-6414-4f7c-b062-4fc202dda29a)

## Description de problème 

J'ai verifié la config du SOA et le listen-on a que une adresse de localhost 127.0.0.1 donc le reseau 192.168.0.0 n'est pas précisé pour le SOA.Ca veut dire que les machines du reseaux ,comme le resolver,ne pouvaient pas faire des requetes. 

![image](https://github.com/user-attachments/assets/cf76e14a-3f71-4b80-9b4f-c40d07a5497d)

## Proposition de solution
Je vais additionner 192.168.0.0/24 dans le Listen-on du SOA ce qui régle le problème
![image](https://github.com/user-attachments/assets/6c328eee-7825-452d-8d0c-744652c22afe)

![image](https://github.com/user-attachments/assets/446c02fd-1b03-4fcd-ad3c-be640a92b39f)

# Situation 3

## Identification du problème

J'ai utilisé la commande ping google.com qui fonctionne donc connexion ok, mais la commande ping woodytoys.lab non ok ,parce que il y a un problème "name or service not known".

![image](https://github.com/user-attachments/assets/2121493b-3376-4f50-9fd3-9d4feda3a4ff)
![image](https://github.com/user-attachments/assets/ea32593c-263a-4637-913a-b72bff859638)


## Collecte des symptomes 

Apres la commande dig @192.168.0.2 www.woodytoys.lab (vers le resolver) et un dig vers le SOA (dig @192.168.0.3 www.woodytoys.lab) j'observe que le nom domaine n'est pas trouvé à cause du resolver et que le SOA ne pose pas le problème.

![image](https://github.com/user-attachments/assets/64eead70-5c7e-4cac-865e-4431a9578b0a)

![image](https://github.com/user-attachments/assets/30dcda1e-8ac1-4f26-99a2-3e509425b078)

J'ai lancé une capture Wireshark sur direction et j'ai relancé le dig:
![image](https://github.com/user-attachments/assets/6ae30c96-cf6a-4e68-84ab-4b98dd8c813b)
"No such name" donc le nom de domaine n'as pas été trouvé qui est la cause du resolver.

## Description de problème 

Je vais verifier la configuration de resolver . Le problème est la zone de woodytoys.lab qui n'est pas precisé

![image](https://github.com/user-attachments/assets/28286fe0-e424-4f54-b7fb-620fecdb80e0)

## Proposition de solution 

Intègrer la "zone "woodtoys.lab" IN {type forward;forwarders{192.168.0.3(la SOA);};forward only;}
  
![image](https://github.com/user-attachments/assets/bd1252e9-bba3-4837-a37e-cf5df272b01d)

Maintenant tout fonctionne comme il faut 

![image](https://github.com/user-attachments/assets/e72b9537-6d2f-46b7-8e93-b9cfd6264c77)




 


