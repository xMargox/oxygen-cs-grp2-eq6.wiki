Il y a 6 paramètres qu'il fallait configurer dans le code fourni dans le `main.py`.

Le premier est l'addresse url du HVAC Simulator.

```self.HOST = "http://34.95.34.5" ```

Ensuite, il fallait mettre notre token pour avoir accès à notre bâtiment, dans notre cas nous avons mis cette valeur comme l'une de nos variables d'environnement, car c'est une variable qui est une information sensible. On voulait aussi que le système nous donn eune erreur si un token n'est pas fournie.

```self.TOKEN = os.environ["TOKEN"]```

La troisième variable est celle qui défini le nombre de tickets, donc d'appels aux méthodes de contrôle de température par le simulateur, pour contrôler les appels à ces dernières. Dans notre cas, c'est une autre variables d'environnement que nous mettons par défaut à 1 si une valeur n'est pas donnée parce que nous estimons qu'une variance de 5 degrés est celle par défaut qu'on rencontrera avec les valeurs min et max par défauts détaillées plus bas.

```self.TICKETS = os.environ.get("TICKETS", 1)```

La température maximale est aussi une variable d'environnement que nous pouvons personnaliser sinon elle est mise par défaut à 21°C, car nous prenons en compte la température souhaitable pour des entrepôts chauffés.

```self.T_MAX = os.environ.get("T_MAX", 21)```

Même chose pour la température minimale, on a mis une variable d'environnement pour permettre de changer sa valeur ou une valeur de 15°C par défaut.
self.T_MIN = os.environ.get("T_MIN", 15)  # Setup your min temperature here

Le dernier paramètre pour la database n'a pas été paramétrisé, car nous n'avons pas traité les enregistrements dans la database.
self.DATABASE = None  # Setup your database here