# code client -> serveur

### code coté client

**hote = "localhost"**
**port = 12800**


**connexion= socket.socket(socket.AF_INET, socket.SOCK_STREAM)**

**connexion.connect((hote, port))**

**print("Connexion établie avec le serveur sur le port {}".format(port))**

on demande a l'utilisateur de rentrer les valeurs et le signe de l'opération a faire
valeur=input()
signe=input()
valeur2=input()
    
ensuite on encode les données pour les transmettre au serveur   
**valeur= valeur.encode()**
**signe= signe.encode()**
**valeur2= valeur2.encode()**
    
  et on les envoie au serveur  
**connexion.send(valeur)**
**connexion.send(signe)**    
**connexion.send(valeur2)**

on stocke la donné que nous renvoie le serveur dans une variable et on l'affiche
**msg_recu = print("le resultat est", connexion.recv(1024))**

et on arrette la connexion avec le serveur

print("Fermeture de la connexion")
**connexion.close()**