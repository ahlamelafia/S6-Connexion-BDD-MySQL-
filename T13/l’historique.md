1.1. Afficher l’historique complet
Tapez la commande suivante :
git log
Réalisation
PS C:\Users\SZA\Desktop\S6\S6-Connexion-BDD-MySQL-> git log
commit 79060a1e1e1f57f2205909460c0b8a1ee37de623 (HEAD -> main)
Author: ahlam el afia <ahlamelafia2001@gmail.com>
Date:   Fri Dec 25 12:21:40 2026 +0100

    T12

commit 87f927bd1e29056e27be8d802b0948b36b06cd59 (origin/main, origin/HEAD)
Author: ahlam el afia <ahlamelafia2001@gmail.com>
Date:   Fri Dec 25 12:02:22 2026 +0100


2.2. Afficher la vue compacte d’une ligne
Tapez :
git log --oneline
Réalisation
PS C:\Users\SZA\Desktop\S6\S6-Connexion-BDD-MySQL-> git log --oneline
79060a1 (HEAD -> main) T12
87f927b (origin/main, origin/HEAD) T11
f77fc7e T10
77a4558 T8
a8c5d8e T9
8a69445 T8
7b200a7 T8
66adda6 T7
8701ee4 T6
:


3.3. Limiter le nombre de résultats
Si votre projet compte des dizaines de versions et que vous ne voulez voir que les 3 dernières :

git log -n 3 --oneline
Réalisation
PS C:\Users\SZA\Desktop\S6\S6-Connexion-BDD-MySQL-> git log -n 3 --oneline
>> 
79060a1 (HEAD -> main) T12
87f927b (origin/main, origin/HEAD) T11
f77fc7e T10
PS C:\Users\SZA\Desktop\S6\S6-Connexion-BDD-MySQL-> 
