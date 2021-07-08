# S3GROProjet

## Utilisation du PID

Dans le cadre du projet, nous vous fournissons l'essentiel du code du PID. Le changement de ses paramètres depuis la communication JSON est même déjà en place (voir la fin de la méthode ``readMsg()``). Cependant, le code du PID n'est pas lié à vos capteurs ou le moteur, il faut compléter cette partie. Vous avez peut-être remarqué ces 3 fonctions à la fin du fichier :


```CPP
// Fonctions pour le PID
double PIDmeasurement(){
  // To do
}
void PIDcommand(double cmd){
  // To do
}
void PIDgoalReached(){
  // To do
}
```

 - ``PIDmeasurement()`` sert à récupérer la position en cours suivie par ce PID (l'entrée avant le calcul de l'erreur).
 - ``PIDcommand()`` sert à transmettre la commande à votre moteur (la sortie).
 - ``PIDgoalReached()`` est appelé lorsque le but a été atteint.

Ces trois fonctions sont appelées automatiquement par la méthode ``run()`` de l'objet PID. Cette méthode est déjà appelée dans la fonction ``loop()``. Pour bien comprendre leur rôle, on peut étudier le code de cette méthode (disponible [ici](https://github.com/UdeS-GRO/LibS3GRO/blob/cec113d877aad5604a8b5f3c9f1cfe33e19d4710/src/PID/PID.cpp#L39)) :

```CPP
void PID::run(){
    // if enabled and time to run iteration
    if(millis() >= measureTime_ && enable_){

        //actualDt_ = millis() - measureTime_;
        measureTime_ = millis() + dtMs_;
        double error = goal_ - measurementFunc_(); // Calcul de l'erreur (PIDmeasurement(...))
        
        // if goal reached
        if(fabs(error)<epsilon_){                  // Vérifie si le but a été atteint (erreur sous le seuil epsilon).

            atGoal_ = true;
            enable_ = false;
            if (atGoalFunc != nullptr){     
                atGoalFunc();                      // Appel de PIDgoalReached(...)
            }
        }else{
            commandFunc_(computeCommand(error));   // Envoie au moteur la commande calculée (PIDcommand(...)).
        }
       lastMeasureTime_ =  measureTime_;
    }

}
```
L'objet PID peut être configuré dynamiquement avec des fonctions différentes selon les besoins. C'est le rôle des appels aux méthodes ``set*Func(...)`` au moment de créer l'objet ``pid_`` dans le fichier principal. Donc, lorsqu'on fait un appel à ``measurementFunc_()`` dans le code du PID, on fait indirectement un appel à la fonction configurée par ``setMeasurementFunc``, qui dans le code de départ est ``PIDmeasurement``.

On voit bien le calcul de l'erreur (variable ``double error``) à partir de la mesure fournie par ``PIDmeasurement`` dès le début de la fonction.

Ensuite, on vérifie si la consigne a été atteinte en vérifiant si l'erreur tombe sous un certain seuil (``epsilon``). Si c'est le cas, la méthode ``run()`` fera un appel à ``PIDgoalReached()`` afin d'avertir automatiquement que le but a été atteint, ce qui pourrait être utilisé pour signaler des transitions dans votre machine à états finis.

Finalement, une fois la commande calculée par ``computeCommand(...)``, qui se charge de tous les calculs (erreur proportionnelle, dérivée et intégrale), on peut la transmettre par le biais de ``PIDcommand``.

Vous devez donc au moins modifier la méthode ``PIDmeasurement`` pour récupérer la position du robot (ou l'angle du pendule) et modifier ``PIDcommand`` pour transmettre le résultat au moteur (normalement avec ``setPWM(...)``).

Finalement, vous avez probablement aussi remarqué qu'il n'y avait qu'un seul objet PID, alors que votre système en possède probablement deux. Vous devez donc créer un deuxième objet PID, tout en lui affectant des méthodes de mesure et de commande différentes. En effet, le deuxième PID ne suit pas la position du chariot, mais l'angle de votre pendule, et vous devrez penser à une méthode de commande qui permet de combiner les sorties des deux PIDs.