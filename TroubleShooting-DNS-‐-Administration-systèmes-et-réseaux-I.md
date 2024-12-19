# Situation 1
## Identification du problème

J'ai utilisé la commande ping google.com depuis l'ordinateur direction des clients pour voir si il a accéss à la connexion.

![image](https://github.com/user-attachments/assets/feffb37e-035b-4367-9815-967dbb28dfaf)

Temporary failure in name resolution donc un problem lié au DNS.

## Collecte des symptomes

J'ai commencé par essayer un nslookup google.com dans la console de direction,et je vois que c'est un problem de récursion de la partie "Got recursion not available from 192.168.0.2",mais j'ai aussi fait un dig et on trouve l'avertissement "WARNING: recursion requested but not available".

![image](https://github.com/user-attachments/assets/ac2198c2-5ec0-4efb-a519-4e0ddb88b9ac)

## Description du probléme
Si la recursion n'est pas disponible ca veut dire qu'on a un componant de notre resaux qui est mal configuré. Ici ca doit etre le resolver donc j'ai verifié son fichier de configuration. L'adresse IP du réseau est 192.168.0.0 et donc contraire à celle dans la config 192.168.1.0.

![image](https://github.com/user-attachments/assets/a2f9e959-698b-4e57-b0dc-b5a23950a96f)

## Proposition de la solution 
Modifier la config pour qu'elle contient le bon IP du réseau.

![image](https://github.com/user-attachments/assets/5b7539c7-e292-4af8-9213-10e8b1d99ab1)

Maitenant le ping fonctionne et on n'a plus des avertissement dans le dig

![image](https://github.com/user-attachments/assets/8e32fb80-97ba-4e23-9710-aa8003ab9e50)

