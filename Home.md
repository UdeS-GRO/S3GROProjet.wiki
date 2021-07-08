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
                atGoalFunc();                     // Appel de PIDgoalReached(...)
            }
        }else{
            commandFunc_(computeCommand(error));  // Envoie au moteur la commande calculée (PIDcommand(...)).
        }
       lastMeasureTime_ =  measureTime_;
    }

}
```