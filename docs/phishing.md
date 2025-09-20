# 🐟 Runbook - Réponse à un phishing

## 🎯 Objectif
Réagir rapidement à une campagne de phishing signalée par un utilisateur.

## 🔎 Étapes
1. **Identification**
   - Vérifier l’email suspect (expéditeur, lien, pièces jointes).
   - Demander à l’utilisateur de NE PAS cliquer sur les liens.

2. **Confinement**
   - Bloquer le domaine ou l’IP malveillante au niveau proxy/firewall.
   - Alerter tous les utilisateurs via un message interne.

3. **Éradication**
   - Supprimer les emails similaires (Exchange, O365 Security & Compliance).
   - Forcer la réinitialisation de mots de passe si des clics ont été confirmés.

4. **Récupération**
   - Vérifier les comptes impactés.
   - Surveiller l’activité inhabituelle (sign-ins suspects).

5. **Leçon retenue**
   - Mettre à jour les règles antispam.
   - Former les utilisateurs à mieux reconnaître les tentatives.