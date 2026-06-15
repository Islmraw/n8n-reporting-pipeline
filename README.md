# n8n-reporting-pipeline

> Reporting hebdomadaire automatisé du pipeline commercial : agrégation des métriques, génération de rapport et diffusion multi-canal. Conçu par **[Isenji](https://isenji.fr)**, conseil en automatisation IA.

## Description du système

Ce dépôt contient le workflow [n8n](https://n8n.io) qui produit le **rapport hebdomadaire de performance** du tunnel d'acquisition. Chaque vendredi, il agrège les indicateurs clés depuis Notion, met en forme un rapport synthétique, puis le diffuse par email et Telegram.

```text
Notion (Prospects)  ─►  Agrégation des KPI  ─►  Mise en forme du rapport  ─►  Email (Brevo) + Telegram
```

## Workflows inclus

| Workflow | Fichier | Déclencheur | Rôle |
| --- | --- | --- | --- |
| **Rapport Hebdo — Métriques Pipeline** | [`Rapport_Hebdo_Metriques_Pipeline.json`](workflows/Rapport_Hebdo_Metriques_Pipeline.json) | Cron — vendredi 17h00 | Calcul des KPI hebdomadaires + diffusion email & Telegram |

### Métriques typiques calculées

- Nombre de prospects scrapés / contactés sur la semaine
- Taux d'ouverture et de réponse des emails
- Répartition du pipeline par statut (À contacter → Signé)
- Leads chauds, RDV pris, chiffre d'affaires généré

## Technologies

- **n8n** — orchestration et planification (Cron)
- **Notion API** — source des données pipeline
- **Brevo (Sendinblue)** — envoi du rapport par email
- **Telegram** — notification de synthèse instantanée

## Cas d'usage

- **Pilotage hebdomadaire** d'une activité de prospection sans reporting manuel
- Visibilité instantanée sur la performance commerciale pour un dirigeant ou un client
- Brique de reporting réutilisable au sommet d'un tunnel d'acquisition complet

## Importer dans n8n

1. Dans n8n → **Workflows** → **Import from File**.
2. Importez [`workflows/Rapport_Hebdo_Metriques_Pipeline.json`](workflows/Rapport_Hebdo_Metriques_Pipeline.json).
3. Reconnectez vos credentials : **Notion**, **Brevo**, **Telegram**.
4. Adaptez l'ID de la base Notion et les destinataires du rapport.
5. Vérifiez le déclencheur Cron (vendredi 17h00) puis activez le workflow.

> **Note de sécurité** — L'export ne contient **aucune clé d'API** : seules les références de credentials sont conservées. Configurez vos secrets dans `Settings → Credentials`.

## Auteur

**Isenji** — Conseil & ingénierie en automatisation IA · [isenji.fr](https://isenji.fr)
