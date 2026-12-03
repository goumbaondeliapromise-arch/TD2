
Algorithme Repartition_Electricite

Variables
    i, j : entier
    TotalDemande, PDisponible : réel
    Reste, EnergieAttribuee : réel
    N : entier
    Noms : tableau[1..6] de chaîne
    Demande : tableau[1..6] de réel
    Delestage : tableau[1..6] de réel
    Energie : tableau[1..6] de réel
    Minimum : réel
    Trouve : booléen

Début

    // Initialisation des arrondissements

    Noms[1] <- "Lumumba"
    Noms[2] <- "Mvoumvou"
    Noms[3] <- "Tie-Tie"
    Noms[4] <- "Loandjili"
    Noms[5] <- "Mongo-Mpoukou"
    Noms[6] <- "Ngoyo"

    TotalDemande <- 0

    // Saisie des données

    Pour i <- 1 à 6 Faire
        Afficher("Demande électrique de ", Noms[i])
        Lire(Demande[i])

        Afficher("Heures de délestage déjà subies")
        Lire(Delestage[i])

        TotalDemande <- TotalDemande + Demande[i]
    FinPour

    Afficher("Puissance disponible en MW")
    Lire(PDisponible)

    // Vérification de la puissance disponible

    Si PDisponible >= TotalDemande Alors

        Pour i <- 1 à 6 Faire
            Energie[i] <- Demande[i]
        FinPour

        Afficher("Toute la ville est alimentée.")

    Sinon

        // Initialisation de l'énergie

        Pour i <- 1 à 6 Faire
            Energie[i] <- 0
        FinPour

        Reste <- PDisponible

        // Répartition équitable de l'énergie

        TantQue Reste > 0 Faire

            Minimum <- 999999
            Trouve <- Faux

            Pour i <- 1 à 6 Faire

                Si (Delestage[i] < 24) ET
                   (Energie[i] < Demande[i]) Alors

                    Si Delestage[i] < Minimum Alors
                        Minimum <- Delestage[i]
                        Trouve <- Vrai
                    FinSi

                FinSi

            FinPour

            Si Trouve = Faux Alors
                Reste <- 0

            Sinon

                N <- 0

                Pour i <- 1 à 6 Faire
                    Si (Delestage[i] = Minimum) ET
                       (Energie[i] < Demande[i]) Alors
                        N <- N + 1
                    FinSi
                FinPour

                EnergieAttribuee <- Reste / N

                Pour i <- 1 à 6 Faire

                    Si (Delestage[i] = Minimum) ET
                       (Energie[i] < Demande[i]) Alors

                        Si EnergieAttribuee <=
                           Demande[i] - Energie[i] Alors

                            Energie[i] <- Energie[i] +
                                          EnergieAttribuee

                        Sinon

                            Energie[i] <- Demande[i]

                        FinSi

                    FinSi

                FinPour

                Reste <- 0

            FinSi

        FinTantQue

    FinSi

    // Affichage des résultats

    Pour i <- 1 à 6 Faire

        Afficher("Arrondissement : ", Noms[i])
        Afficher("Demande : ", Demande[i], " MW")
        Afficher("Energie attribuée : ", Energie[i], " MW")

    FinPour

Fin
