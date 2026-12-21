ALMAZ STORY — Bulk Epin API bridge (омодасозӣ)

Ин ZIP версияи охирини дизайнро нигоҳ медорад ва server bridge илова мекунад.

Чӣ лозим аст:
1) Хостинг/VPS ё платформае, ки Node.js 18+ ва Node.js fetch-ро дастгирӣ мекунад.
2) Дар сервер папкаи server-ро deploy кунед.
3) Дар environment-и сервер тағйирёбандаи BULKEPIN_API_KEY-ро гузоред. Калиди воқеиро дар ин ZIP ё index.html нанависед.
4) PORT ихтиёрӣ аст (бо нобаёнӣ 3000).
5) Фармони оғоз: node server/server.js

Endpoint-ҳои санҷишӣ:
GET /api/health
GET /api/bulkepin/ping
GET /api/bulkepin/catalog
GET /api/bulkepin/products?kind=topups
GET /api/bulkepin/offers?id=CATEGORY_ID

Муҳим:
- Ин bridge калидро танҳо дар сервер нигоҳ медорад.
- Фармоиши воқеӣ ҳоло қасдан баста аст: POST /api/bulkepin/orders ҷавоби 403 медиҳад.
- Пеш аз фаъол кардани харид, бояд пардохти муштарӣ тасдиқ шавад, нарх ва Player ID санҷида шавад, идоракунии такрори фармоиш (idempotency) ва сабти ҳолати фармоиш илова шавад.
- Bulk Epin фармоишро аз баланси пешпардохти reseller мегирад; ин пул аз пардохти муштарӣ ҷудо аст.
- API Key-ро ба касе нафиристед ва дар чат ҷойгир накунед.

Ҳоло ин ZIP барои deploy ва санҷиши пайвасти API омода аст, аммо пополнениеи воқеӣ то пайваст шудани хостинг, тасдиқи пардохти муштарӣ ва фаъолсозии бехатари endpoint-и фармоиш кор намекунад.
