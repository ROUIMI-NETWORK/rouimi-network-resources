# Cloud Security Assessment Checklist · AWS · Azure · GCP

Classeur Excel gratuit pour évaluer la sécurité d'un environnement cloud : **75 contrôles** (25 par cloud) alignés sur les
**CIS Foundations Benchmarks**, avec pour chaque contrôle le risque, la commande de vérification (`aws`, `az`, `gcloud`) et la criticité.
Le **Dashboard** se met à jour tout seul : avancement, score de conformité, NOK critiques par cloud, matrice de risque.

**[Télécharger le classeur Excel](ROUIMI-NETWORK-Cloud-Security-Assessment-Checklist.xlsx)**

![Dashboard (exemple, données fictives)](preview-dashboard.png)

*Aperçu avec des statuts d'exemple (données fictives). Le classeur téléchargé démarre avec tous les contrôles « À auditer ».*

## Comment l'utiliser

1. Ouvrir l'onglet du cloud (AWS, Azure ou GCP) avec un compte d'audit en lecture seule.
2. Exécuter la commande de la colonne « Vérification », choisir le Statut (OK / NOK / N/A) et noter la preuve.
3. Pour chaque NOK : Responsable et Échéance.
4. Lire le Dashboard.

<div dir="rtl">

استعملو فالـ audit ديال الـ cloud ديالك ولا ديال الـ clients ديالك. إلى عجبك، بارطاجيه وخلي ليا feedback فالباج <span dir="ltr">@rouimi.network</span>.

</div>

## Sources

Contrôles alignés par section sur les CIS Foundations Benchmarks (AWS, Microsoft Azure, Google Cloud) de [cisecurity.org](https://www.cisecurity.org/cis-benchmarks).
Structure par cloud inspirée de la « Cloud Security Assessment Checklist » d'eNeoteric Consultancy Services. Formulation, risques et commandes : ROUIMI NETWORK.
Point de départ pour une revue de sécurité, pas un audit CIS complet. À exécuter uniquement sur des environnements que vous êtes autorisé à auditer.

---
© 2026 Mohamed Rouimi · ROUIMI NETWORK. Partage libre et encouragé, tel quel. Ne pas modifier, ne pas retirer le nom de l'auteur, ne pas revendre.
