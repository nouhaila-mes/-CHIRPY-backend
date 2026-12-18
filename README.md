# Chirpy — backend

Serveur Express + TypeScript du fil rouge Chirpy (cours React JS, M2 MBDS), repris de https://github.com/REACT2627/backend. Frontend qui l'utilise : https://github.com/khamrichzineb6/tp3_effects. Données **en mémoire** : tout repart du seed à chaque redémarrage (et les identifiants changent).

```bash
npm install
npm run dev                         # http://localhost:3001
$env:DELAY_MS=400; npm run dev      # PowerShell : latence artificielle de 400 ms
```

Variables (voir `.env.example`) : `PORT` (3001), `JWT_SECRET`, `CORS_ORIGIN` (`http://localhost:5173`), `DELAY_MS` (0).

Comptes du seed : `alice` / `alice123`, `bob` / `bob123`, `charlie` / `charlie123`.

## Routes

🔒 = en-tête `Authorization: Bearer <token>` obligatoire. Les erreurs ont la forme `{ "error": "message" }`.

| Méthode | Route | Corps | Réponse |
| --- | --- | --- | --- |
| GET | `/health` | | `{ status: "ok" }` |
| POST | `/auth/register` | `{ username, password, displayName }` | 201 `{ token, user }` · 400 · 409 |
| POST | `/auth/login` | `{ username, password }` | `{ token, user }` · 401 |
| GET | `/auth/me` 🔒 | | `PublicUser` · 401 |
| GET | `/users/:id` | | `PublicUser` · 404 |
| GET | `/posts` | | `PostView[]`, du plus récent au plus ancien |
| GET | `/posts/:id` | | `PostView` · 404 |
| POST | `/posts` 🔒 | `{ content }` (1 à 280 caractères) | 201 `PostView` · 400 |
| PATCH | `/posts/:id` 🔒 | `{ content }` | `PostView` · 400 · 403 (pas l'auteur) · 404 |
| DELETE | `/posts/:id` 🔒 | | 204 · 403 (pas l'auteur) · 404 |
| POST | `/posts/:id/like` 🔒 | | `PostView` (like basculé) · 404 |
| POST | `/posts/:id/favorite` 🔒 | | `PostView` (favori basculé) · 404 |

Le token est facultatif sur les `GET` : avec lui, `likedByMe` et `favoritedByMe` sont calculés pour l'utilisateur connecté.

```ts
interface PublicUser { id: string; username: string; displayName: string; bio: string; createdAt: string }

interface PostView {
  id: string;
  author: PublicUser;
  content: string;
  createdAt: string;
  updatedAt?: string;   // présent après une modification
  likes: number;
  likedByMe: boolean;
  favoritedByMe: boolean;
}
```

## Ajouts du TP 3 (partie 4)

`PATCH /posts/:id`, `DELETE /posts/:id` et `POST /posts/:id/favorite` n'existaient pas dans le dépôt d'origine : ils ont été ajoutés pour éditer, supprimer et mettre en favori depuis le frontend.
