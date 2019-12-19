# coté serveur

**import socket**

**hote = 'localhost'**

**port = 12800**

**connexion_principale = socket.socket(socket.AF_INET, socket.SOCK_STREAM)**

**connexion_principale.bind((hote, port))**

**connexion_principale.listen(5)**

**print("Le serveur écoute à présent sur le port {}".format(port))**

connexion_avec_client, infos_connexion = connexion_principale.accept()

je crée 4 variable 2 nombres entier, une chaîne de caractère et une variable vide

**msg1 = int(connexion_avec_client.recv(1024).decode())**

**msg2 = connexion_avec_client.recv(1024).decode()**

**msg3 = int(connexion_avec_client.recv(1024).decode())**

**resultat =""**

je crées mes conditions en fonction du signe que me renvoie le coté client

je remplis ma variable résultat avec le calcul que va renvoyer le serveur

et j'utilise la fonction str() pour le transformer en chaine de caractère

et je renvoie le résultat vers le coté client

**if msg2 == "*":**

    **resultat=  msg1 * msg3**

    **print(resultat)**

    **resultat = str(resultat).encode()**

    **connexion_avec_client.send(resultat)**

elif msg2 == "/":

    resultat=  msg1 / msg3

    resultat = str(resultat).encode()

    connexion_avec_client.send(resultat)

elif msg2 == "+":

    resultat= msg1 + msg3

    print(resultat)

    resultat = str(resultat).encode()

    connexion_avec_client.send(resultat)

else:

    resultat=  msg1 - msg3

    print(resultat)

    resultat = str(resultat).encode()

    connexion_avec_client.send(resultat)

   
#print("Fermeture de la connexion")

#connexion_avec_client.close()

#connexion_principale.close()
