# Pattern « Human-in-the-loop »

Aucune action **irréversible** (envoi, publication, suppression, exécution) sans **validation humaine**.

- L'agent prépare l'action et l'**explique** (quoi, pourquoi, impact).
- Notification hors-bande (ex. Telegram / Slack) avec **Approuver / Rejeter** + time-out.
- La décision (et son auteur) est **journalisée** → piste d'audit.

Voir aussi le lab SOC qui applique ce pattern : [soc-wazuh-n8n](https://github.com/tech2021-tech/soc-wazuh-n8n).
