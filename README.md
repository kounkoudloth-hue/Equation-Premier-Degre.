# Equation-Premier-Degre.
EXERCICE 1 : RESOLUTION D'UNE EQUATION DU PREMIER DEGRE

Algorithme Resolution_Equation

Variables
    a, b, x : Réel

Début
    Ecrire("Entrer a :")
    Lire(a)

    Ecrire("Entrer b :")
    Lire(b)

    Si a = 0 Alors
        Si b = 0 Alors
            Ecrire("Infinité de solutions")
        Sinon
            Ecrire("Aucune solution")
        FinSi
    Sinon
        x ← -b / a
        Ecrire("La solution est :", x)
    FinSi

Fin 