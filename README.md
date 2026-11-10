# NasusBeatbox

![](.github/assets/hero.jpg)

Gestionnaire de comptes League of Legends pour Windows. Ce dépôt ne contient que
les versions téléchargeables — le code source est privé.

Il sert aussi de source à la mise à jour automatique de l'application, ce qui est
la raison pour laquelle il est public : l'app peut lire ce flux sans aucun jeton,
et n'a donc aucun secret à transporter.

## Installer

1. Va dans **[Releases](../../releases/latest)** et télécharge `NasusBeatboxInstaller.exe`.
2. Double-clique. Rien d'autre à faire, aucun dossier à choisir.

Windows affichera « Windows a protégé votre ordinateur » au premier lancement :
l'exe n'est pas signé, un certificat étant payant. Clique sur **Informations
complémentaires**, puis **Exécuter quand même**. Une seule fois.

**Windows 11 :** si « Le Contrôle intelligent des applications » bloque l'installation,
il n'existe aucune exception possible pour une seule app. Sécurité Windows → Contrôle
des applications et du navigateur → Paramètres du Contrôle intelligent des applications
→ **Désactivé**. L'antivirus reste actif, et c'est à faire une seule fois par PC.

## Au premier démarrage

L'application demande comment tu veux t'en servir :

- **À plusieurs** — colle le code de partage que t'a donné la personne qui l'a
  déjà installée, et c'est fini.
- **Tout seul** — tes comptes restent dans un fichier sur ton PC. Rien à créer
  nulle part. Ajoute ta propre clé API Riot si tu veux que les rangs se mettent à jour
  seuls ; sans elle, l'app range tes comptes et les lance. Pense à exporter de temps en
  temps une **sauvegarde .nasus** (bouton « Sauvegarde ») et à la ranger hors du PC :
  c'est elle qui te rendra tout après une réinitialisation de Windows.

## Mises à jour

L'application vérifie seule les nouvelles versions, les télécharge en fond, et
propose de redémarrer pour les poser. Rien à refaire à la main.

## Crédits

Illustration : art officiel de Cipher, Honkai: Star Rail, propriété de HoYoverse.
Projet non affilié à HoYoverse ni à Riot Games.
