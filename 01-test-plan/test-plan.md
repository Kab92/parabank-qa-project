# Plan de test - ParaBank
## 1. Introduction
- **Objectif**: Valider le bon fonctionnement de l'application bancaire ParaBank
- **Application testée**: ParaBank (https://parabank.parasoft.com)
- **Auteur**: [Abdelaziz]
- **Date**: Décembre 2026
  
## 2. Périmètre
**Inclus:**
- Inscription (Register) et Connexion (Login)
- Accounts Overview
- Open New Account
- Transfer Funds
- Bill Pay
- Find Transactions
- Update Contact Info
- Request Loan

**Exclus:**
- Tests de performance
- Tests de sécurité avancés
- Services SOAP

## 3. Types de tests
- Tests fonctionnels
- Tests négatifs
- Tests aux valeurs limites
- Tests exploratoires
- Tests API (Postman)
- Tests de régression (automatisation)

## 4. Environnement de test
- **URL**: https://parabank.parasoft.com
- **Navigateurs**: Chrome, Firefox
- **Système**: Windows / macOS

## 5. Outils
- Gestion des tests: Excel / Google Sheets
- Gestion des bugs: Jira ou GitHub Issues
- API: Postman
- Automatisation: Robot Framework
- Versioning: GitHub

## 6. Risques
- Application publique: les données sont partagées avec d'autres utilisateurs
- Réinitialisation périodique de la base de données
- Instabilité possible du serveur de démonstration

## 7. Critères d'entrée / sortie
**Entrée:**
- Application accessible
- Compte utilisateur créé

**Sortie:**
- 100% des cas de test exécutés
- Tous les bugs critiques documentés

## 8. Livrables
- Cas de test
- Bug reports
- Collection Postman
- Scripts d'automatisation
- Rapport de test final

## 9. Planning
| Étape | Durée estimée |
|-------|---------------|
| Exploration + Plan de test | 2 jours |
| Cas de test | 4 jours |
| Exécution + bugs | 3 jours |
| Tests API | 4 jours |
| Automatisation | 10 jours |
| Rapport final | 2 jours |
