
# Integración de GitHub Actions con Jira

## Objetivo

Automatizar la actualización de tickets de Jira mediante GitHub Actions y la API REST de Jira.

## Funcionamiento del pipeline

El workflow se ejecuta automáticamente al realizar un push a GitHub.

- Detecta la clave del ticket en el nombre de la rama o en el mensaje del último commit.
- Agrega un comentario con el autor, la rama, el mensaje y el enlace del commit.
- Cambia el estado del ticket a Code Review.
- Asigna automáticamente el campo Code Reviewer.
- Si no encuentra una clave de Jira, finaliza sin errores y sin modificar tickets.
- Solo procesa tickets del proyecto TEST.

## Secrets requeridos

- `JIRA_BASE_URL`
- `JIRA_EMAIL`
- `JIRA_API_TOKEN`
- `JIRA_REVIEWER_ACCOUNT_ID`
- `JIRA_REVIEWER_FIELD_ID`

Las credenciales se almacenan en GitHub Secrets y no se incluyen en el código fuente.

## Pruebas realizadas

| Rama | Resultado |
| --- | --- |
| feature/TEST-1-integracion | Ticket actualizado correctamente. |
| feature/sin-ticket | Ejecución exitosa sin modificar tickets. |

## Tecnologías utilizadas

- Git y GitHub
- GitHub Actions
- Jira REST API v3
- Python
- YAML
