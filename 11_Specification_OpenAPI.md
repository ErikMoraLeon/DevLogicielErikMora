# Habitudes · 11 — Spécification de l’API (OpenAPI)

Erik Mora León · M1 Sciences cognitives · Développement logiciel

---

<a id="doc-030"></a>

# openapi.json

Fichier source · `11_API/openapi.json`

## Répertoire des opérations

| Méthode | Chemin | Opération |
|---|---|---|
| GET | `/` | Today |
| GET | `/calendrier` | Calendar |
| GET | `/occurrences/{occurrence_id}` | Occurrence Details |
| POST | `/habitudes/{habit_id}/action` | Log Spontaneous |
| GET | `/occurrences/{occurrence_id}/consigner` | Log Occurrence |
| POST | `/occurrences/{occurrence_id}/consigner` | Submit Log |
| GET | `/identites` | Identities |
| GET | `/identites/nouvelle` | New Identity |
| POST | `/identites/nouvelle` | Submit Identity |
| GET | `/identites/{identity_id}` | Identity Details |
| POST | `/identites/{identity_id}/activer` | Activate Identity |
| GET | `/identites/{identity_id}/objectifs/nouveau` | New Goal |
| POST | `/identites/{identity_id}/objectifs/nouveau` | Submit Goal |
| GET | `/objectifs/{goal_id}` | Goal Details |
| GET | `/identites/{identity_id}/objectifs/associer` | Pick Goal |
| POST | `/identites/{identity_id}/objectifs/associer` | Link Goal |
| GET | `/objectifs/{goal_id}/habitudes/associer` | Pick Habit |
| POST | `/objectifs/{goal_id}/habitudes/associer` | Link Habit |
| GET | `/habitudes/nouvelle` | New Habit |
| POST | `/habitudes/nouvelle` | Submit Habit |
| GET | `/habitudes/{habit_id}` | Habit Details |
| GET | `/habitudes/{habit_id}/modifier` | Edit Habit |
| POST | `/habitudes/{habit_id}/modifier` | Submit Habit Edit |
| GET | `/progression` | Progress |
| GET | `/habitudes/{habit_id}/rappel` | Reminder |
| POST | `/habitudes/{habit_id}/rappel` | Submit Reminder |
| GET | `/arbre` | Tree |
| GET | `/archives` | Archives |
| GET | `/habitudes/{habit_id}/archive/{action}` | Archive Confirmation |
| POST | `/habitudes/{habit_id}/archive/{action}` | Submit Archive |
| GET | `/cycle/{resource}/{entity_id}/{action}` | Lifecycle Confirmation |
| POST | `/cycle/{resource}/{entity_id}/{action}` | Submit Lifecycle |
| GET | `/synchronisation` | Sync Queue |
| GET | `/api/v1/identities` | Identities |
| POST | `/api/v1/identities` | Create Identity |
| GET | `/api/v1/identities/{identity_id}` | Identity Details |
| PATCH | `/api/v1/identities/{identity_id}` | Patch Identity |
| GET | `/api/v1/goals` | Goals |
| POST | `/api/v1/goals` | Create Goal |
| GET | `/api/v1/goals/{goal_id}` | Goal Details |
| PATCH | `/api/v1/goals/{goal_id}` | Patch Goal |
| PUT | `/api/v1/identities/{identity_id}/goals/{goal_id}` | Link Goal |
| DELETE | `/api/v1/identities/{identity_id}/goals/{goal_id}` | Unlink Goal |
| PUT | `/api/v1/goals/{goal_id}/completion` | Complete Goal |
| GET | `/api/v1/habits` | Habits |
| POST | `/api/v1/habits` | Create Habit |
| GET | `/api/v1/habits/{habit_id}` | Habit Details |
| PATCH | `/api/v1/habits/{habit_id}` | Patch Habit |
| PUT | `/api/v1/goals/{goal_id}/habits/{habit_id}` | Link Habit |
| DELETE | `/api/v1/goals/{goal_id}/habits/{habit_id}` | Unlink Habit |
| GET | `/api/v1/habits/{habit_id}/schedule` | Schedule |
| POST | `/api/v1/habits/{habit_id}/occurrences/spontaneous` | Spontaneous |
| GET | `/api/v1/today` | Today |
| GET | `/api/v1/calendar` | Calendar |
| GET | `/api/v1/occurrences/{occurrence_id}` | Occurrence Details |
| POST | `/api/v1/occurrences/{occurrence_id}/logs` | Log |
| GET | `/api/v1/progress` | Progress |
| GET | `/api/v1/xp-events` | Xp Events |
| GET | `/api/v1/habits/{habit_id}/reminder` | Reminder Details |
| PUT | `/api/v1/habits/{habit_id}/reminder` | Update Reminder |
| GET | `/api/v1/relationship-tree` | Tree |
| GET | `/api/v1/archives` | Archives |
| GET | `/api/v1/{resource}/{entity_id}/archive-preview` | Archive Preview |
| PUT | `/api/v1/{resource}/{entity_id}/archive` | Archive |
| DELETE | `/api/v1/{resource}/{entity_id}/archive` | Restore |
| PUT | `/api/v1/{resource}/{entity_id}/activation` | Activate |
| PUT | `/api/v1/{resource}/{entity_id}/suspension` | Suspend |

## Contrat intégral

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "Projet Habitudes",
    "version": "0.1.0"
  },
  "paths": {
    "/": {
      "get": {
        "summary": "Today",
        "operationId": "today__get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/calendrier": {
      "get": {
        "summary": "Calendar",
        "operationId": "calendar_calendrier_get",
        "parameters": [
          {
            "name": "month",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Month"
            }
          },
          {
            "name": "day",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "date"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Day"
            }
          },
          {
            "name": "habit",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "",
              "title": "Habit"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/occurrences/{occurrence_id}": {
      "get": {
        "summary": "Occurrence Details",
        "operationId": "occurrence_details_occurrences__occurrence_id__get",
        "parameters": [
          {
            "name": "occurrence_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Occurrence Id"
            }
          },
          {
            "name": "habit",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "",
              "title": "Habit"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/habitudes/{habit_id}/action": {
      "post": {
        "summary": "Log Spontaneous",
        "operationId": "log_spontaneous_habitudes__habit_id__action_post",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/occurrences/{occurrence_id}/consigner": {
      "get": {
        "summary": "Log Occurrence",
        "operationId": "log_occurrence_occurrences__occurrence_id__consigner_get",
        "parameters": [
          {
            "name": "occurrence_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Occurrence Id"
            }
          },
          {
            "name": "origin",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "today",
              "title": "Origin"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Log",
        "operationId": "submit_log_occurrences__occurrence_id__consigner_post",
        "parameters": [
          {
            "name": "occurrence_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Occurrence Id"
            }
          },
          {
            "name": "origin",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "today",
              "title": "Origin"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/identites": {
      "get": {
        "summary": "Identities",
        "operationId": "identities_identites_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/identites/nouvelle": {
      "get": {
        "summary": "New Identity",
        "operationId": "new_identity_identites_nouvelle_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Identity",
        "operationId": "submit_identity_identites_nouvelle_post",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/identites/{identity_id}": {
      "get": {
        "summary": "Identity Details",
        "operationId": "identity_details_identites__identity_id__get",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/identites/{identity_id}/activer": {
      "post": {
        "summary": "Activate Identity",
        "operationId": "activate_identity_identites__identity_id__activer_post",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/identites/{identity_id}/objectifs/nouveau": {
      "get": {
        "summary": "New Goal",
        "operationId": "new_goal_identites__identity_id__objectifs_nouveau_get",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Goal",
        "operationId": "submit_goal_identites__identity_id__objectifs_nouveau_post",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/objectifs/{goal_id}": {
      "get": {
        "summary": "Goal Details",
        "operationId": "goal_details_objectifs__goal_id__get",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/identites/{identity_id}/objectifs/associer": {
      "get": {
        "summary": "Pick Goal",
        "operationId": "pick_goal_identites__identity_id__objectifs_associer_get",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Link Goal",
        "operationId": "link_goal_identites__identity_id__objectifs_associer_post",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/objectifs/{goal_id}/habitudes/associer": {
      "get": {
        "summary": "Pick Habit",
        "operationId": "pick_habit_objectifs__goal_id__habitudes_associer_get",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Link Habit",
        "operationId": "link_habit_objectifs__goal_id__habitudes_associer_post",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/habitudes/nouvelle": {
      "get": {
        "summary": "New Habit",
        "operationId": "new_habit_habitudes_nouvelle_get",
        "parameters": [
          {
            "name": "goal",
            "in": "query",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Habit",
        "operationId": "submit_habit_habitudes_nouvelle_post",
        "parameters": [
          {
            "name": "goal",
            "in": "query",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/habitudes/{habit_id}": {
      "get": {
        "summary": "Habit Details",
        "operationId": "habit_details_habitudes__habit_id__get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/habitudes/{habit_id}/modifier": {
      "get": {
        "summary": "Edit Habit",
        "operationId": "edit_habit_habitudes__habit_id__modifier_get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Habit Edit",
        "operationId": "submit_habit_edit_habitudes__habit_id__modifier_post",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/progression": {
      "get": {
        "summary": "Progress",
        "operationId": "progress_progression_get",
        "parameters": [
          {
            "name": "scope",
            "in": "query",
            "required": false,
            "schema": {
              "enum": [
                "profile",
                "identity",
                "goal",
                "habit"
              ],
              "type": "string",
              "default": "profile",
              "title": "Scope"
            }
          },
          {
            "name": "entity",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "",
              "title": "Entity"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/habitudes/{habit_id}/rappel": {
      "get": {
        "summary": "Reminder",
        "operationId": "reminder_habitudes__habit_id__rappel_get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Reminder",
        "operationId": "submit_reminder_habitudes__habit_id__rappel_post",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/arbre": {
      "get": {
        "summary": "Tree",
        "operationId": "tree_arbre_get",
        "parameters": [
          {
            "name": "identity",
            "in": "query",
            "required": false,
            "schema": {
              "type": "string",
              "default": "",
              "title": "Identity"
            }
          },
          {
            "name": "include_inactive",
            "in": "query",
            "required": false,
            "schema": {
              "type": "boolean",
              "default": false,
              "title": "Include Inactive"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/archives": {
      "get": {
        "summary": "Archives",
        "operationId": "archives_archives_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/habitudes/{habit_id}/archive/{action}": {
      "get": {
        "summary": "Archive Confirmation",
        "operationId": "archive_confirmation_habitudes__habit_id__archive__action__get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          },
          {
            "name": "action",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "archive",
                "restore"
              ],
              "type": "string",
              "title": "Action"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Archive",
        "operationId": "submit_archive_habitudes__habit_id__archive__action__post",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          },
          {
            "name": "action",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "archive",
                "restore"
              ],
              "type": "string",
              "title": "Action"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/cycle/{resource}/{entity_id}/{action}": {
      "get": {
        "summary": "Lifecycle Confirmation",
        "operationId": "lifecycle_confirmation_cycle__resource___entity_id___action__get",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          },
          {
            "name": "action",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "archive",
                "restore"
              ],
              "type": "string",
              "title": "Action"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Submit Lifecycle",
        "operationId": "submit_lifecycle_cycle__resource___entity_id___action__post",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          },
          {
            "name": "action",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "archive",
                "restore"
              ],
              "type": "string",
              "title": "Action"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/synchronisation": {
      "get": {
        "summary": "Sync Queue",
        "operationId": "sync_queue_synchronisation_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/api/v1/identities": {
      "get": {
        "summary": "Identities",
        "operationId": "identities_api_v1_identities_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "items": {
                    "$ref": "#/components/schemas/Identity"
                  },
                  "type": "array",
                  "title": "Response Identities Api V1 Identities Get"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Create Identity",
        "operationId": "create_identity_api_v1_identities_post",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/IdentityInput"
              }
            }
          },
          "required": true
        },
        "responses": {
          "201": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Identity"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/identities/{identity_id}": {
      "get": {
        "summary": "Identity Details",
        "operationId": "identity_details_api_v1_identities__identity_id__get",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/IdentityDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "patch": {
        "summary": "Patch Identity",
        "operationId": "patch_identity_api_v1_identities__identity_id__patch",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/IdentityPatch"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Identity"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/goals": {
      "get": {
        "summary": "Goals",
        "operationId": "goals_api_v1_goals_get",
        "parameters": [
          {
            "name": "available_for_identity_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Available For Identity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Goal"
                  },
                  "title": "Response Goals Api V1 Goals Get"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Create Goal",
        "operationId": "create_goal_api_v1_goals_post",
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/NewGoal"
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Goal"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/goals/{goal_id}": {
      "get": {
        "summary": "Goal Details",
        "operationId": "goal_details_api_v1_goals__goal_id__get",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/GoalDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "patch": {
        "summary": "Patch Goal",
        "operationId": "patch_goal_api_v1_goals__goal_id__patch",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/GoalPatch"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Goal"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/identities/{identity_id}/goals/{goal_id}": {
      "put": {
        "summary": "Link Goal",
        "operationId": "link_goal_api_v1_identities__identity_id__goals__goal_id__put",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          },
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/IdentityGoal"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "delete": {
        "summary": "Unlink Goal",
        "operationId": "unlink_goal_api_v1_identities__identity_id__goals__goal_id__delete",
        "parameters": [
          {
            "name": "identity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Identity Id"
            }
          },
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "Successful Response"
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/goals/{goal_id}/completion": {
      "put": {
        "summary": "Complete Goal",
        "operationId": "complete_goal_api_v1_goals__goal_id__completion_put",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Goal"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/habits": {
      "get": {
        "summary": "Habits",
        "operationId": "habits_api_v1_habits_get",
        "parameters": [
          {
            "name": "available_for_goal_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Available For Goal Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Habit"
                  },
                  "title": "Response Habits Api V1 Habits Get"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "post": {
        "summary": "Create Habit",
        "operationId": "create_habit_api_v1_habits_post",
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/NewHabit"
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Habit"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/habits/{habit_id}": {
      "get": {
        "summary": "Habit Details",
        "operationId": "habit_details_api_v1_habits__habit_id__get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HabitDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "patch": {
        "summary": "Patch Habit",
        "operationId": "patch_habit_api_v1_habits__habit_id__patch",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/HabitPatch"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HabitDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/goals/{goal_id}/habits/{habit_id}": {
      "put": {
        "summary": "Link Habit",
        "operationId": "link_habit_api_v1_goals__goal_id__habits__habit_id__put",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          },
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/GoalHabit"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "delete": {
        "summary": "Unlink Habit",
        "operationId": "unlink_habit_api_v1_goals__goal_id__habits__habit_id__delete",
        "parameters": [
          {
            "name": "goal_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Goal Id"
            }
          },
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "Successful Response"
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/habits/{habit_id}/schedule": {
      "get": {
        "summary": "Schedule",
        "operationId": "schedule_api_v1_habits__habit_id__schedule_get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ScheduleDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/habits/{habit_id}/occurrences/spontaneous": {
      "post": {
        "summary": "Spontaneous",
        "operationId": "spontaneous_api_v1_habits__habit_id__occurrences_spontaneous_post",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/SpontaneousInput"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/OccurrenceDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/today": {
      "get": {
        "summary": "Today",
        "operationId": "today_api_v1_today_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Today"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/calendar": {
      "get": {
        "summary": "Calendar",
        "operationId": "calendar_api_v1_calendar_get",
        "parameters": [
          {
            "name": "month",
            "in": "query",
            "required": true,
            "schema": {
              "type": "string",
              "title": "Month"
            }
          },
          {
            "name": "date",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "date"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Date"
            }
          },
          {
            "name": "habit_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/CalendarMonth"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/occurrences/{occurrence_id}": {
      "get": {
        "summary": "Occurrence Details",
        "operationId": "occurrence_details_api_v1_occurrences__occurrence_id__get",
        "parameters": [
          {
            "name": "occurrence_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Occurrence Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/OccurrenceDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/occurrences/{occurrence_id}/logs": {
      "post": {
        "summary": "Log",
        "operationId": "log_api_v1_occurrences__occurrence_id__logs_post",
        "parameters": [
          {
            "name": "occurrence_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Occurrence Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/LogInput"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/OccurrenceDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/progress": {
      "get": {
        "summary": "Progress",
        "operationId": "progress_api_v1_progress_get",
        "parameters": [
          {
            "name": "scope",
            "in": "query",
            "required": false,
            "schema": {
              "enum": [
                "profile",
                "identity",
                "goal",
                "habit"
              ],
              "type": "string",
              "default": "profile",
              "title": "Scope"
            }
          },
          {
            "name": "entity_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Entity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProgressSummary"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/xp-events": {
      "get": {
        "summary": "Xp Events",
        "operationId": "xp_events_api_v1_xp_events_get",
        "parameters": [
          {
            "name": "scope",
            "in": "query",
            "required": false,
            "schema": {
              "enum": [
                "profile",
                "identity",
                "goal",
                "habit"
              ],
              "type": "string",
              "default": "profile",
              "title": "Scope"
            }
          },
          {
            "name": "entity_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Entity Id"
            }
          },
          {
            "name": "start",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "date"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Start"
            }
          },
          {
            "name": "end",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "date"
                },
                {
                  "type": "null"
                }
              ],
              "title": "End"
            }
          },
          {
            "name": "offset",
            "in": "query",
            "required": false,
            "schema": {
              "type": "integer",
              "minimum": 0,
              "default": 0,
              "title": "Offset"
            }
          },
          {
            "name": "limit",
            "in": "query",
            "required": false,
            "schema": {
              "type": "integer",
              "maximum": 100,
              "minimum": 1,
              "default": 25,
              "title": "Limit"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/XPHistory"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/habits/{habit_id}/reminder": {
      "get": {
        "summary": "Reminder Details",
        "operationId": "reminder_details_api_v1_habits__habit_id__reminder_get",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ReminderDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "put": {
        "summary": "Update Reminder",
        "operationId": "update_reminder_api_v1_habits__habit_id__reminder_put",
        "parameters": [
          {
            "name": "habit_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Habit Id"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ReminderInput"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ReminderDetails"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/relationship-tree": {
      "get": {
        "summary": "Tree",
        "operationId": "tree_api_v1_relationship_tree_get",
        "parameters": [
          {
            "name": "identity_id",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string",
                  "format": "uuid"
                },
                {
                  "type": "null"
                }
              ],
              "title": "Identity Id"
            }
          },
          {
            "name": "include_inactive",
            "in": "query",
            "required": false,
            "schema": {
              "type": "boolean",
              "default": false,
              "title": "Include Inactive"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/TreeIdentity"
                  },
                  "title": "Response Tree Api V1 Relationship Tree Get"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/archives": {
      "get": {
        "summary": "Archives",
        "operationId": "archives_api_v1_archives_get",
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          }
        }
      }
    },
    "/api/v1/{resource}/{entity_id}/archive-preview": {
      "get": {
        "summary": "Archive Preview",
        "operationId": "archive_preview_api_v1__resource___entity_id__archive_preview_get",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ArchivePreview"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/{resource}/{entity_id}/archive": {
      "put": {
        "summary": "Archive",
        "operationId": "archive_api_v1__resource___entity_id__archive_put",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "anyOf": [
                  {
                    "$ref": "#/components/schemas/ArchiveInput"
                  },
                  {
                    "type": "null"
                  }
                ],
                "title": "Data"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "anyOf": [
                    {
                      "$ref": "#/components/schemas/Identity"
                    },
                    {
                      "$ref": "#/components/schemas/Goal"
                    },
                    {
                      "$ref": "#/components/schemas/Habit"
                    }
                  ],
                  "title": "Response Archive Api V1  Resource   Entity Id  Archive Put"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      },
      "delete": {
        "summary": "Restore",
        "operationId": "restore_api_v1__resource___entity_id__archive_delete",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "anyOf": [
                    {
                      "$ref": "#/components/schemas/Identity"
                    },
                    {
                      "$ref": "#/components/schemas/Goal"
                    },
                    {
                      "$ref": "#/components/schemas/Habit"
                    }
                  ],
                  "title": "Response Restore Api V1  Resource   Entity Id  Archive Delete"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/{resource}/{entity_id}/activation": {
      "put": {
        "summary": "Activate",
        "operationId": "activate_api_v1__resource___entity_id__activation_put",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "anyOf": [
                    {
                      "$ref": "#/components/schemas/Identity"
                    },
                    {
                      "$ref": "#/components/schemas/Goal"
                    },
                    {
                      "$ref": "#/components/schemas/Habit"
                    }
                  ],
                  "title": "Response Activate Api V1  Resource   Entity Id  Activation Put"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/api/v1/{resource}/{entity_id}/suspension": {
      "put": {
        "summary": "Suspend",
        "operationId": "suspend_api_v1__resource___entity_id__suspension_put",
        "parameters": [
          {
            "name": "resource",
            "in": "path",
            "required": true,
            "schema": {
              "enum": [
                "identities",
                "goals",
                "habits"
              ],
              "type": "string",
              "title": "Resource"
            }
          },
          {
            "name": "entity_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "title": "Entity Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "anyOf": [
                    {
                      "$ref": "#/components/schemas/Identity"
                    },
                    {
                      "$ref": "#/components/schemas/Goal"
                    },
                    {
                      "$ref": "#/components/schemas/Habit"
                    }
                  ],
                  "title": "Response Suspend Api V1  Resource   Entity Id  Suspension Put"
                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "ArchiveInput": {
        "properties": {
          "affected_habit_ids": {
            "anyOf": [
              {
                "items": {
                  "type": "string",
                  "format": "uuid"
                },
                "type": "array",
                "uniqueItems": true
              },
              {
                "type": "null"
              }
            ],
            "title": "Affected Habit Ids"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "title": "ArchiveInput"
      },
      "ArchivePreview": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status"
          },
          "affected_habit_ids": {
            "items": {
              "type": "string",
              "format": "uuid"
            },
            "type": "array",
            "title": "Affected Habit Ids"
          },
          "relationships": {
            "items": {
              "anyOf": [
                {
                  "$ref": "#/components/schemas/IdentityGoal"
                },
                {
                  "$ref": "#/components/schemas/GoalHabit"
                }
              ]
            },
            "type": "array",
            "title": "Relationships"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "id",
          "status",
          "affected_habit_ids",
          "relationships"
        ],
        "title": "ArchivePreview"
      },
      "CalendarMonth": {
        "properties": {
          "month": {
            "type": "string",
            "title": "Month"
          },
          "date": {
            "type": "string",
            "format": "date",
            "title": "Date"
          },
          "indicators": {
            "additionalProperties": {
              "additionalProperties": {
                "type": "integer"
              },
              "type": "object"
            },
            "propertyNames": {
              "format": "date"
            },
            "type": "object",
            "title": "Indicators"
          },
          "occurrences": {
            "items": {
              "$ref": "#/components/schemas/OccurrenceDetails"
            },
            "type": "array",
            "title": "Occurrences"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "month",
          "date",
          "indicators",
          "occurrences"
        ],
        "title": "CalendarMonth"
      },
      "Configuration": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "steps": {
            "items": {
              "$ref": "#/components/schemas/HabitStep"
            },
            "type": "array",
            "title": "Steps"
          },
          "schedule": {
            "$ref": "#/components/schemas/HabitSchedule"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "steps",
          "schedule"
        ],
        "title": "Configuration"
      },
      "Goal": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "completed_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Completed At"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title"
        ],
        "title": "Goal"
      },
      "GoalDetails": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "completed_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Completed At"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "identities": {
            "items": {
              "$ref": "#/components/schemas/Identity"
            },
            "type": "array",
            "title": "Identities"
          },
          "habits": {
            "items": {
              "$ref": "#/components/schemas/Habit"
            },
            "type": "array",
            "title": "Habits"
          },
          "progress": {
            "$ref": "#/components/schemas/ProgressSummary"
          },
          "lifecycle_history": {
            "items": {
              "$ref": "#/components/schemas/LifecycleChange"
            },
            "type": "array",
            "title": "Lifecycle History"
          },
          "link_history": {
            "items": {
              "$ref": "#/components/schemas/LinkChange"
            },
            "type": "array",
            "title": "Link History"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "identities",
          "habits",
          "progress",
          "lifecycle_history",
          "link_history"
        ],
        "title": "GoalDetails"
      },
      "GoalHabit": {
        "properties": {
          "goal_id": {
            "type": "string",
            "format": "uuid",
            "title": "Goal Id"
          },
          "habit_id": {
            "type": "string",
            "format": "uuid",
            "title": "Habit Id"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "goal_id",
          "habit_id"
        ],
        "title": "GoalHabit"
      },
      "GoalPatch": {
        "properties": {
          "title": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Title"
          },
          "description": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Description"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "title": "GoalPatch"
      },
      "HTTPValidationError": {
        "properties": {
          "detail": {
            "items": {
              "$ref": "#/components/schemas/ValidationError"
            },
            "type": "array",
            "title": "Detail"
          }
        },
        "type": "object",
        "title": "HTTPValidationError"
      },
      "Habit": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description"
          },
          "type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Type"
          },
          "behavior": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Behavior"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "schedules": {
            "items": {
              "$ref": "#/components/schemas/Configuration"
            },
            "type": "array",
            "title": "Schedules"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "description",
          "type",
          "behavior",
          "schedules"
        ],
        "title": "Habit"
      },
      "HabitDetails": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description"
          },
          "type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Type"
          },
          "behavior": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Behavior"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "schedules": {
            "items": {
              "$ref": "#/components/schemas/Configuration"
            },
            "type": "array",
            "title": "Schedules"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "steps": {
            "items": {
              "$ref": "#/components/schemas/HabitStep"
            },
            "type": "array",
            "title": "Steps"
          },
          "schedule": {
            "$ref": "#/components/schemas/HabitSchedule"
          },
          "goals": {
            "items": {
              "$ref": "#/components/schemas/Goal"
            },
            "type": "array",
            "title": "Goals"
          },
          "effective_active": {
            "type": "boolean",
            "title": "Effective Active"
          },
          "progress": {
            "$ref": "#/components/schemas/ProgressSummary"
          },
          "lifecycle_history": {
            "items": {
              "$ref": "#/components/schemas/LifecycleChange"
            },
            "type": "array",
            "title": "Lifecycle History"
          },
          "link_history": {
            "items": {
              "$ref": "#/components/schemas/LinkChange"
            },
            "type": "array",
            "title": "Link History"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "description",
          "type",
          "behavior",
          "schedules",
          "steps",
          "schedule",
          "goals",
          "effective_active",
          "progress",
          "lifecycle_history",
          "link_history"
        ],
        "title": "HabitDetails"
      },
      "HabitPatch": {
        "properties": {
          "title": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Title"
          },
          "description": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Description"
          },
          "type": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "build",
                  "reduce"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Type"
          },
          "behavior": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Behavior"
          },
          "steps": {
            "anyOf": [
              {
                "items": {
                  "$ref": "#/components/schemas/StepInput"
                },
                "type": "array"
              },
              {
                "type": "null"
              }
            ],
            "title": "Steps"
          },
          "schedule": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/ScheduleInput"
              },
              {
                "type": "null"
              }
            ]
          },
          "effective_date": {
            "anyOf": [
              {
                "type": "string",
                "format": "date"
              },
              {
                "type": "null"
              }
            ],
            "title": "Effective Date"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "title": "HabitPatch"
      },
      "HabitSchedule": {
        "properties": {
          "frequency": {
            "type": "string",
            "enum": [
              "unscheduled",
              "daily",
              "weekly"
            ],
            "title": "Frequency",
            "default": "unscheduled"
          },
          "weekdays": {
            "items": {
              "type": "integer",
              "maximum": 6.0,
              "minimum": 0.0
            },
            "type": "array",
            "title": "Weekdays"
          },
          "times": {
            "items": {
              "type": "string",
              "format": "time"
            },
            "type": "array",
            "title": "Times"
          },
          "version": {
            "type": "integer",
            "title": "Version"
          },
          "effective_date": {
            "type": "string",
            "format": "date",
            "title": "Effective Date"
          },
          "time_zone": {
            "type": "string",
            "title": "Time Zone"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "version",
          "effective_date",
          "time_zone"
        ],
        "title": "HabitSchedule"
      },
      "HabitStep": {
        "properties": {
          "label": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Label"
          },
          "duration_minutes": {
            "anyOf": [
              {
                "type": "number",
                "exclusiveMinimum": 0.0
              },
              {
                "type": "null"
              }
            ],
            "title": "Duration Minutes"
          },
          "difficulty": {
            "type": "integer",
            "maximum": 5.0,
            "minimum": 1.0,
            "title": "Difficulty",
            "default": 1
          },
          "optional": {
            "type": "boolean",
            "title": "Optional",
            "default": false
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "position": {
            "type": "integer",
            "title": "Position"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "label",
          "position"
        ],
        "title": "HabitStep"
      },
      "Identity": {
        "properties": {
          "name": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Name"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "image": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Image"
          },
          "emoji": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Emoji"
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "under_development"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "name"
        ],
        "title": "Identity"
      },
      "IdentityDetails": {
        "properties": {
          "name": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Name"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "image": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Image"
          },
          "emoji": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Emoji"
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "under_development"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "goals": {
            "items": {
              "$ref": "#/components/schemas/Goal"
            },
            "type": "array",
            "title": "Goals"
          },
          "progress": {
            "$ref": "#/components/schemas/ProgressSummary"
          },
          "lifecycle_history": {
            "items": {
              "$ref": "#/components/schemas/LifecycleChange"
            },
            "type": "array",
            "title": "Lifecycle History"
          },
          "link_history": {
            "items": {
              "$ref": "#/components/schemas/LinkChange"
            },
            "type": "array",
            "title": "Link History"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "name",
          "goals",
          "progress",
          "lifecycle_history",
          "link_history"
        ],
        "title": "IdentityDetails"
      },
      "IdentityGoal": {
        "properties": {
          "identity_id": {
            "type": "string",
            "format": "uuid",
            "title": "Identity Id"
          },
          "goal_id": {
            "type": "string",
            "format": "uuid",
            "title": "Goal Id"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "identity_id",
          "goal_id"
        ],
        "title": "IdentityGoal"
      },
      "IdentityInput": {
        "properties": {
          "name": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Name"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "image": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Image"
          },
          "emoji": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Emoji"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "name"
        ],
        "title": "IdentityInput"
      },
      "IdentityPatch": {
        "properties": {
          "name": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Name"
          },
          "description": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Description"
          },
          "image": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Image"
          },
          "emoji": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Emoji"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "title": "IdentityPatch"
      },
      "LifecycleChange": {
        "properties": {
          "resource": {
            "type": "string",
            "enum": [
              "identities",
              "goals",
              "habits"
            ],
            "title": "Resource"
          },
          "entity_id": {
            "type": "string",
            "format": "uuid",
            "title": "Entity Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status"
          },
          "changed_at": {
            "type": "string",
            "format": "date-time",
            "title": "Changed At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "resource",
          "entity_id",
          "status",
          "changed_at"
        ],
        "title": "LifecycleChange"
      },
      "LinkChange": {
        "properties": {
          "link": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/IdentityGoal"
              },
              {
                "$ref": "#/components/schemas/GoalHabit"
              }
            ],
            "title": "Link"
          },
          "added": {
            "type": "boolean",
            "title": "Added"
          },
          "changed_at": {
            "type": "string",
            "format": "date-time",
            "title": "Changed At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "link",
          "added",
          "changed_at"
        ],
        "title": "LinkChange"
      },
      "LogChange": {
        "properties": {
          "operation_id": {
            "type": "string",
            "format": "uuid",
            "title": "Operation Id"
          },
          "previous_steps": {
            "additionalProperties": {
              "$ref": "#/components/schemas/StepLog"
            },
            "propertyNames": {
              "format": "uuid"
            },
            "type": "object",
            "title": "Previous Steps"
          },
          "previous_outcome": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "avoided_completely",
                  "reduced_partially",
                  "not_avoided"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Previous Outcome"
          },
          "previous_outcome_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Previous Outcome At"
          },
          "action_at": {
            "type": "string",
            "format": "date-time",
            "title": "Action At"
          },
          "confirmed_at": {
            "type": "string",
            "format": "date-time",
            "title": "Confirmed At"
          },
          "saved_locally_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Saved Locally At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "operation_id",
          "previous_steps",
          "previous_outcome",
          "action_at",
          "confirmed_at"
        ],
        "title": "LogChange"
      },
      "LogInput": {
        "properties": {
          "operation_id": {
            "type": "string",
            "format": "uuid",
            "title": "Operation Id"
          },
          "steps": {
            "additionalProperties": {
              "anyOf": [
                {
                  "type": "string",
                  "enum": [
                    "completed",
                    "partial",
                    "not_completed"
                  ]
                },
                {
                  "type": "null"
                }
              ]
            },
            "propertyNames": {
              "format": "uuid"
            },
            "type": "object",
            "title": "Steps"
          },
          "outcome": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "avoided_completely",
                  "reduced_partially",
                  "not_avoided"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Outcome"
          },
          "action_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Action At"
          },
          "saved_locally_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Saved Locally At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "operation_id"
        ],
        "title": "LogInput"
      },
      "NewGoal": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "identity_id": {
            "type": "string",
            "format": "uuid",
            "title": "Identity Id"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "identity_id"
        ],
        "title": "NewGoal"
      },
      "NewHabit": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Type"
          },
          "behavior": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Behavior"
          },
          "steps": {
            "items": {
              "$ref": "#/components/schemas/StepInput"
            },
            "type": "array",
            "title": "Steps"
          },
          "schedule": {
            "$ref": "#/components/schemas/ScheduleInput"
          },
          "goal_id": {
            "type": "string",
            "format": "uuid",
            "title": "Goal Id"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "type",
          "goal_id"
        ],
        "title": "NewHabit"
      },
      "Occurrence": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "habit_id": {
            "type": "string",
            "format": "uuid",
            "title": "Habit Id"
          },
          "habit_type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Habit Type"
          },
          "configuration": {
            "$ref": "#/components/schemas/Configuration"
          },
          "scheduled_date": {
            "type": "string",
            "format": "date",
            "title": "Scheduled Date"
          },
          "scheduled_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Scheduled At"
          },
          "opens_at": {
            "type": "string",
            "format": "date-time",
            "title": "Opens At"
          },
          "closes_at": {
            "type": "string",
            "format": "date-time",
            "title": "Closes At"
          },
          "spontaneous": {
            "type": "boolean",
            "title": "Spontaneous",
            "default": false
          },
          "cancelled_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Cancelled At"
          },
          "cancellation_reason": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "rescheduled",
                  "inactive"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Cancellation Reason"
          },
          "xp_eligible": {
            "type": "boolean",
            "title": "Xp Eligible",
            "default": true
          },
          "penalty_eligible": {
            "type": "boolean",
            "title": "Penalty Eligible",
            "default": true
          },
          "goal_ids": {
            "items": {
              "type": "string",
              "format": "uuid"
            },
            "type": "array",
            "title": "Goal Ids"
          },
          "identity_ids": {
            "items": {
              "type": "string",
              "format": "uuid"
            },
            "type": "array",
            "title": "Identity Ids"
          },
          "scale_version": {
            "type": "integer",
            "title": "Scale Version",
            "default": 1
          },
          "steps": {
            "additionalProperties": {
              "$ref": "#/components/schemas/StepLog"
            },
            "propertyNames": {
              "format": "uuid"
            },
            "type": "object",
            "title": "Steps"
          },
          "outcome": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "avoided_completely",
                  "reduced_partially",
                  "not_avoided"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Outcome"
          },
          "outcome_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Outcome At"
          },
          "changes": {
            "items": {
              "$ref": "#/components/schemas/LogChange"
            },
            "type": "array",
            "title": "Changes"
          },
          "settled": {
            "type": "boolean",
            "title": "Settled",
            "default": false
          },
          "reward_basis": {
            "type": "integer",
            "title": "Reward Basis",
            "default": 0
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "habit_id",
          "habit_type",
          "configuration",
          "scheduled_date",
          "scheduled_at",
          "opens_at",
          "closes_at",
          "goal_ids",
          "identity_ids"
        ],
        "title": "Occurrence"
      },
      "OccurrenceDetails": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "habit_id": {
            "type": "string",
            "format": "uuid",
            "title": "Habit Id"
          },
          "habit_type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Habit Type"
          },
          "configuration": {
            "$ref": "#/components/schemas/Configuration"
          },
          "scheduled_date": {
            "type": "string",
            "format": "date",
            "title": "Scheduled Date"
          },
          "scheduled_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Scheduled At"
          },
          "opens_at": {
            "type": "string",
            "format": "date-time",
            "title": "Opens At"
          },
          "closes_at": {
            "type": "string",
            "format": "date-time",
            "title": "Closes At"
          },
          "spontaneous": {
            "type": "boolean",
            "title": "Spontaneous",
            "default": false
          },
          "cancelled_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Cancelled At"
          },
          "cancellation_reason": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "rescheduled",
                  "inactive"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Cancellation Reason"
          },
          "xp_eligible": {
            "type": "boolean",
            "title": "Xp Eligible",
            "default": true
          },
          "penalty_eligible": {
            "type": "boolean",
            "title": "Penalty Eligible",
            "default": true
          },
          "goal_ids": {
            "items": {
              "type": "string",
              "format": "uuid"
            },
            "type": "array",
            "title": "Goal Ids"
          },
          "identity_ids": {
            "items": {
              "type": "string",
              "format": "uuid"
            },
            "type": "array",
            "title": "Identity Ids"
          },
          "scale_version": {
            "type": "integer",
            "title": "Scale Version",
            "default": 1
          },
          "steps": {
            "additionalProperties": {
              "$ref": "#/components/schemas/StepLog"
            },
            "propertyNames": {
              "format": "uuid"
            },
            "type": "object",
            "title": "Steps"
          },
          "outcome": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "avoided_completely",
                  "reduced_partially",
                  "not_avoided"
                ]
              },
              {
                "type": "null"
              }
            ],
            "title": "Outcome"
          },
          "outcome_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Outcome At"
          },
          "changes": {
            "items": {
              "$ref": "#/components/schemas/LogChange"
            },
            "type": "array",
            "title": "Changes"
          },
          "status": {
            "type": "string",
            "title": "Status"
          },
          "logging_available": {
            "type": "boolean",
            "title": "Logging Available"
          },
          "confirmed_xp": {
            "type": "integer",
            "title": "Confirmed Xp"
          },
          "xp_provisional": {
            "type": "boolean",
            "title": "Xp Provisional"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "habit_id",
          "habit_type",
          "configuration",
          "scheduled_date",
          "scheduled_at",
          "opens_at",
          "closes_at",
          "goal_ids",
          "identity_ids",
          "status",
          "logging_available",
          "confirmed_xp",
          "xp_provisional"
        ],
        "title": "OccurrenceDetails"
      },
      "ProgressSummary": {
        "properties": {
          "scope": {
            "type": "string",
            "enum": [
              "profile",
              "identity",
              "goal",
              "habit"
            ],
            "title": "Scope"
          },
          "entity_id": {
            "anyOf": [
              {
                "type": "string",
                "format": "uuid"
              },
              {
                "type": "null"
              }
            ],
            "title": "Entity Id"
          },
          "balance": {
            "type": "integer",
            "title": "Balance"
          },
          "level": {
            "type": "integer",
            "title": "Level"
          },
          "current_threshold": {
            "type": "integer",
            "title": "Current Threshold"
          },
          "next_threshold": {
            "type": "integer",
            "title": "Next Threshold"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "scope",
          "entity_id",
          "balance",
          "level",
          "current_threshold",
          "next_threshold"
        ],
        "title": "ProgressSummary"
      },
      "ReminderDetails": {
        "properties": {
          "preference": {
            "$ref": "#/components/schemas/ReminderPreference"
          },
          "schedule": {
            "$ref": "#/components/schemas/HabitSchedule"
          },
          "effective_active": {
            "type": "boolean",
            "title": "Effective Active"
          },
          "channel": {
            "type": "string",
            "const": "in_app",
            "title": "Channel"
          },
          "delivery_available": {
            "type": "boolean",
            "title": "Delivery Available"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "preference",
          "schedule",
          "effective_active",
          "channel",
          "delivery_available"
        ],
        "title": "ReminderDetails"
      },
      "ReminderInput": {
        "properties": {
          "enabled": {
            "type": "boolean",
            "title": "Enabled"
          },
          "time": {
            "anyOf": [
              {
                "type": "string",
                "format": "time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Time"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "enabled"
        ],
        "title": "ReminderInput"
      },
      "ReminderPreference": {
        "properties": {
          "enabled": {
            "type": "boolean",
            "title": "Enabled"
          },
          "time": {
            "anyOf": [
              {
                "type": "string",
                "format": "time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Time"
          },
          "habit_id": {
            "type": "string",
            "format": "uuid",
            "title": "Habit Id"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "enabled",
          "habit_id"
        ],
        "title": "ReminderPreference"
      },
      "ScheduleDetails": {
        "properties": {
          "schedule": {
            "$ref": "#/components/schemas/HabitSchedule"
          },
          "upcoming": {
            "items": {
              "$ref": "#/components/schemas/Occurrence"
            },
            "type": "array",
            "title": "Upcoming"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "schedule",
          "upcoming"
        ],
        "title": "ScheduleDetails"
      },
      "ScheduleInput": {
        "properties": {
          "frequency": {
            "type": "string",
            "enum": [
              "unscheduled",
              "daily",
              "weekly"
            ],
            "title": "Frequency",
            "default": "unscheduled"
          },
          "weekdays": {
            "items": {
              "type": "integer",
              "maximum": 6.0,
              "minimum": 0.0
            },
            "type": "array",
            "title": "Weekdays"
          },
          "times": {
            "items": {
              "type": "string",
              "format": "time"
            },
            "type": "array",
            "title": "Times"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "title": "ScheduleInput"
      },
      "SpontaneousInput": {
        "properties": {
          "action_at": {
            "type": "string",
            "format": "date-time",
            "title": "Action At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "action_at"
        ],
        "title": "SpontaneousInput"
      },
      "StepInput": {
        "properties": {
          "label": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Label"
          },
          "duration_minutes": {
            "anyOf": [
              {
                "type": "number",
                "exclusiveMinimum": 0.0
              },
              {
                "type": "null"
              }
            ],
            "title": "Duration Minutes"
          },
          "difficulty": {
            "type": "integer",
            "maximum": 5.0,
            "minimum": 1.0,
            "title": "Difficulty",
            "default": 1
          },
          "optional": {
            "type": "boolean",
            "title": "Optional",
            "default": false
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "label"
        ],
        "title": "StepInput"
      },
      "StepLog": {
        "properties": {
          "status": {
            "type": "string",
            "enum": [
              "completed",
              "partial",
              "not_completed"
            ],
            "title": "Status"
          },
          "action_at": {
            "type": "string",
            "format": "date-time",
            "title": "Action At"
          },
          "confirmed_at": {
            "type": "string",
            "format": "date-time",
            "title": "Confirmed At"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "status",
          "action_at",
          "confirmed_at"
        ],
        "title": "StepLog"
      },
      "Today": {
        "properties": {
          "date": {
            "type": "string",
            "format": "date",
            "title": "Date"
          },
          "occurrences": {
            "items": {
              "$ref": "#/components/schemas/OccurrenceDetails"
            },
            "type": "array",
            "title": "Occurrences"
          },
          "earlier_editable": {
            "items": {
              "$ref": "#/components/schemas/OccurrenceDetails"
            },
            "type": "array",
            "title": "Earlier Editable"
          },
          "setup_state": {
            "type": "string",
            "enum": [
              "ready",
              "setup_required"
            ],
            "title": "Setup State"
          },
          "progress": {
            "$ref": "#/components/schemas/ProgressSummary"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "date",
          "occurrences",
          "earlier_editable",
          "setup_state",
          "progress"
        ],
        "title": "Today"
      },
      "TreeGoal": {
        "properties": {
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "completed_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Completed At"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "habits": {
            "items": {
              "$ref": "#/components/schemas/TreeHabit"
            },
            "type": "array",
            "title": "Habits"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "habits"
        ],
        "title": "TreeGoal"
      },
      "TreeHabit": {
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "title": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Title"
          },
          "description": {
            "type": "string",
            "title": "Description"
          },
          "type": {
            "type": "string",
            "enum": [
              "build",
              "reduce"
            ],
            "title": "Type"
          },
          "behavior": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 120,
                "minLength": 1
              },
              {
                "type": "null"
              }
            ],
            "title": "Behavior"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "active"
          },
          "schedules": {
            "items": {
              "$ref": "#/components/schemas/Configuration"
            },
            "type": "array",
            "title": "Schedules"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "steps": {
            "items": {
              "$ref": "#/components/schemas/HabitStep"
            },
            "type": "array",
            "title": "Steps"
          },
          "effective_active": {
            "type": "boolean",
            "title": "Effective Active"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "title",
          "description",
          "type",
          "behavior",
          "schedules",
          "steps",
          "effective_active"
        ],
        "title": "TreeHabit"
      },
      "TreeIdentity": {
        "properties": {
          "name": {
            "type": "string",
            "maxLength": 120,
            "minLength": 1,
            "title": "Name"
          },
          "description": {
            "type": "string",
            "title": "Description",
            "default": ""
          },
          "image": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Image"
          },
          "emoji": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Emoji"
          },
          "id": {
            "type": "string",
            "format": "uuid",
            "title": "Id"
          },
          "status": {
            "type": "string",
            "enum": [
              "under_development",
              "active",
              "suspended",
              "archived"
            ],
            "title": "Status",
            "default": "under_development"
          },
          "created_at": {
            "anyOf": [
              {
                "type": "string",
                "format": "date-time"
              },
              {
                "type": "null"
              }
            ],
            "title": "Created At"
          },
          "goals": {
            "items": {
              "$ref": "#/components/schemas/TreeGoal"
            },
            "type": "array",
            "title": "Goals"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "name",
          "goals"
        ],
        "title": "TreeIdentity"
      },
      "ValidationError": {
        "properties": {
          "loc": {
            "items": {
              "anyOf": [
                {
                  "type": "string"
                },
                {
                  "type": "integer"
                }
              ]
            },
            "type": "array",
            "title": "Location"
          },
          "msg": {
            "type": "string",
            "title": "Message"
          },
          "type": {
            "type": "string",
            "title": "Error Type"
          },
          "input": {
            "title": "Input"
          },
          "ctx": {
            "type": "object",
            "title": "Context"
          }
        },
        "type": "object",
        "required": [
          "loc",
          "msg",
          "type"
        ],
        "title": "ValidationError"
      },
      "XPEvent": {
        "properties": {
          "key": {
            "type": "string",
            "title": "Key"
          },
          "occurrence_id": {
            "type": "string",
            "format": "uuid",
            "title": "Occurrence Id"
          },
          "habit_id": {
            "type": "string",
            "format": "uuid",
            "title": "Habit Id"
          },
          "scale_version": {
            "type": "integer",
            "title": "Scale Version"
          },
          "theoretical": {
            "type": "integer",
            "title": "Theoretical"
          },
          "effective": {
            "type": "integer",
            "title": "Effective"
          },
          "reason": {
            "type": "string",
            "title": "Reason"
          },
          "cap_reason": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "null"
              }
            ],
            "title": "Cap Reason"
          },
          "action_at": {
            "type": "string",
            "format": "date-time",
            "title": "Action At"
          },
          "confirmed_at": {
            "type": "string",
            "format": "date-time",
            "title": "Confirmed At"
          },
          "allocations": {
            "additionalProperties": {
              "type": "integer"
            },
            "type": "object",
            "title": "Allocations"
          },
          "compensates": {
            "items": {
              "type": "string"
            },
            "type": "array",
            "title": "Compensates"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "key",
          "occurrence_id",
          "habit_id",
          "scale_version",
          "theoretical",
          "effective",
          "reason",
          "action_at",
          "confirmed_at",
          "allocations"
        ],
        "title": "XPEvent"
      },
      "XPHistory": {
        "properties": {
          "items": {
            "items": {
              "$ref": "#/components/schemas/XPEvent"
            },
            "type": "array",
            "title": "Items"
          },
          "total": {
            "type": "integer",
            "title": "Total"
          },
          "offset": {
            "type": "integer",
            "title": "Offset"
          },
          "limit": {
            "type": "integer",
            "title": "Limit"
          }
        },
        "additionalProperties": false,
        "type": "object",
        "required": [
          "items",
          "total",
          "offset",
          "limit"
        ],
        "title": "XPHistory"
      }
    }
  }
}
```
