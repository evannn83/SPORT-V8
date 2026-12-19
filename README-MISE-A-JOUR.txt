SPORT V9.1 - Reprise de n'importe quelle seance (menu Historique uniquement)

MISE A JOUR GITHUB PAGES
1. Ouvrir le depot GitHub de l'application.
2. Remplacer les fichiers par ceux de ce dossier (index.html, service-worker.js,
   manifest.webmanifest, icon-180.png, icon-192.png, icon-512.png).
   Pour garder tes icones d'origine : ne remplace PAS manifest.webmanifest ni les 3 icon-*.png,
   seuls index.html et service-worker.js ont change.
3. "Commit changes", attendre environ une minute.
4. Fermer completement l'application sur l'iPhone puis la rouvrir.

REPRENDRE UNE SEANCE
- Onglet Seance > Historique > ouvre une seance > bouton "Reprendre cette seance".
- Fonctionne sur TOUTES les seances, anciennes comprises (plus de bandeau sur Accueil / Seance).
- La seance se rouvre avec ses series, ses valeurs, l'echauffement et les donnees Apple Sante.
  Le chrono repart de la duree deja enregistree.
- Elle reste dans l'historique tant que tu ne la termines pas : si tu l'arretes sans enregistrer,
  la version d'origine est conservee.
- Quand tu la termines a nouveau, elle remplace l'ancienne version et garde sa date d'origine.
- Impossible de reprendre une seance si une autre est deja en cours.

Import des donnees de course : dans un exercice cardio > "Importer les donnees de course".
Fichier de test : exemple-health-auto-export.json
