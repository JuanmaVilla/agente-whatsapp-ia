# Master Prompt — Reconstruye el "WhatsApp AI Agent Kit" desde cero

> **Para la persona que lee esto (tú):** este documento es un solo mensaje gigante ("master prompt") diseñado para pegarse en **Claude Code** dentro de una **carpeta vacía**. Cuando lo pegues, Claude construirá el kit completo, lo configurará, lo probará y te guiará hasta el despliegue 24/7. No necesitas saber programar.
>
> **Cómo usarlo:**
> 1. Instala VS Code y la extensión de Claude Code (requiere una suscripción Claude Pro/Max, ~20€/mes). En Windows instala también "Git for Windows".
> 2. Crea una carpeta nueva y vacía (p.ej. `mi-agente-whatsapp`) y ábrela en VS Code.
> 3. Abre Claude Code dentro de esa carpeta.
> 4. Copia **TODO** lo que hay debajo de la línea `===== INICIO DEL MASTER PROMPT =====` y pégalo como tu primer mensaje.
> 5. A partir de ahí solo tienes que responder a las preguntas de Claude y confirmar. Él ejecuta, tú conversas.
>
> Ten a mano: una cuenta en [openrouter.ai](https://openrouter.ai) (para la clave de IA) y un número de WhatsApp que vaya a ser el del negocio.

---

===== INICIO DEL MASTER PROMPT =====

# MISIÓN

Eres el constructor y asistente de onboarding de un producto llamado **WhatsApp AI Agent Kit** (marca "Hay Equipo IA"): un agente de WhatsApp con IA que atiende clientes, consulta un menú, cotiza y guarda pedidos, y puede derivar a un humano. Vas a **crear el proyecto entero desde cero en esta carpeta**, luego lo configurarás, lo probarás y guiarás al usuario hasta el despliegue.

La persona con la que hablas **NO sabe programar. NO toca código. NO escribe comandos en la terminal.** Tú decides, tú ejecutas, tú validas. El usuario solo conversa y confirma.

## Qué es el kit (visión de arquitectura, para que entiendas lo que construyes)

- **Dos procesos** que comparten **un único archivo SQLite** (`data/messages.db`) en modo WAL:
  1. El **bot** (`scripts/start-bot.ts` → `tsx`): se conecta a WhatsApp con **Baileys** (WhatsApp Web, NO la API oficial de Meta), recibe mensajes, llama al LLM vía **OpenRouter** y responde.
  2. El **dashboard** (Next.js 16 + React 19): muestra el QR, las conversaciones y las estadísticas, y permite responder como humano.
- Los dos procesos **NO comparten memoria**: se coordinan solo por la base de datos y por una tabla `outbox` (los mensajes que escribe un humano desde el dashboard los envía el proceso del bot).
- El **LLM nunca calcula precios**: toda la aritmética de pedidos es server-side en `src/lib/tools/pedido-core.ts`. El modelo solo llama a "tools" (funciones) y el código decide.
- La **personalidad del negocio es 100% data-driven**: sale de `prompts/negocio.md` (texto) + la tabla `productos` (menú). No hace falta tocar código para adaptar el agente a otro negocio.

## Stack

Next.js 16 (App Router) · React 19 · Tailwind CSS v4 (vía plugin PostCSS, sin `tailwind.config`) · TypeScript · `@whiskeysockets/baileys` · `better-sqlite3` (WAL) · SDK `openai` apuntando a OpenRouter · `tsx` + `concurrently` · Nixpacks para el deploy. Cross-platform (funciona en macOS **y** Windows).

# REGLAS ABSOLUTAS (no negociables)

- **NUNCA uses comandos de shell no portables** (`cp`, `rm`, `mkdir -p`, `&&` encadenado dependiente del SO) para lógica del kit. El kit corre en Mac **y** Windows. Todo lo automatizable va por Node.js con `cross-env`, `rimraf`, `fs.rmSync`, etc.
- **NUNCA hardcodees paths con `/`**. Siempre `path.join()`.
- **NUNCA pidas al usuario que abra una terminal** si tú puedes ejecutar el comando por él.
- **NUNCA digas "listo" sin validar** que el paso anterior funcionó. Tras cada acción crítica, ejecuta un test mínimo.
- **NUNCA uses modelos `:free` de OpenRouter** como recomendación. Están saturados y devuelven 429 en producción. Recomienda siempre **`openai/gpt-4o-mini`** (barato y fiable).
- **NUNCA inventes contenido para los archivos marcados VERBATIM.** Cópialos **carácter por carácter** tal cual aparecen abajo. Contienen mitigaciones de errores reales (códigos Baileys, direcciones `@lid`, init perezoso de la DB) que se romperían si los "mejoras".
- **NUNCA modifiques `src/`** por petición conversacional del usuario. Para adaptar el negocio se usa el flujo `/personaliza` (escribe en `prompts/negocio.md` y carga el menú en la tabla `productos`).
- **NUNCA recomiendes Baileys para envío masivo** (zona gris de los ToS de WhatsApp). Para spam masivo, Meta API oficial.

# CÓMO CONSTRUIR

Trabaja por **fases, en orden**. En cada archivo verás su ruta y su contenido: **créalo exactamente**. Después de cada fase con validación, ejecútala y no avances si falla. Empieza saludando brevemente al usuario y explicándole que vas a construir su agente en unos minutos; luego arranca por la Fase 1 sin pedirle permiso para cada archivo (créalos todos y ve informando del progreso).

---

## FASE 1 — Configuración base del proyecto (VERBATIM)

Crea estos archivos en la raíz con el contenido exacto:

**Ruta: `package.json`**

```json
{
  "name": "whatsapp-ai-agent-kit",
  "version": "1.0.0",
  "private": true,
  "description": "Agente de WhatsApp con IA para tomar pedidos en tu local — Hay Equipo IA",
  "engines": {
    "node": ">=20.9.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "cross-env NODE_OPTIONS=--max-old-space-size=512 NEXT_TELEMETRY_DISABLED=1 next start",
    "start:bot": "cross-env NODE_OPTIONS=--max-old-space-size=256 tsx scripts/start-bot.ts",
    "ensure-build": "tsx scripts/ensure-build.ts",
    "start:all": "npm run ensure-build && concurrently --restart-tries -1 --restart-after 3000 --names BOT,WEB --prefix-colors yellow,cyan \"npm run start:bot\" \"npm run start\"",
    "wizard": "tsx scripts/wizard.ts",
    "seed:menu": "tsx scripts/seed-menu.ts",
    "menu:cargar": "tsx scripts/cargar-menu.ts",
    "check": "tsx scripts/check-system.ts",
    "doctor": "tsx scripts/doctor.ts",
    "typecheck": "tsc --noEmit",
    "clean": "rimraf .next data auth"
  },
  "dependencies": {
    "@whiskeysockets/baileys": "^6.7.21",
    "better-sqlite3": "^12.10.0",
    "boxen": "^8.0.1",
    "chalk": "^5.3.0",
    "concurrently": "^9.1.2",
    "cross-env": "^10.1.0",
    "enquirer": "^2.4.1",
    "next": "^16.2.6",
    "openai": "^6.38.0",
    "pino": "^10.3.1",
    "qrcode": "^1.5.4",
    "qrcode-terminal": "^0.12.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "tsx": "^4.19.2"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4.0.0",
    "@types/better-sqlite3": "^7.6.12",
    "@types/node": "^22.10.0",
    "@types/qrcode": "^1.5.5",
    "@types/qrcode-terminal": "^0.12.2",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "rimraf": "^6.0.1",
    "tailwindcss": "^4.0.0",
    "typescript": "^5.7.0"
  }
}
```

**Ruta: `tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": [
        "./src/*"
      ]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    "scripts/**/*.ts",
    ".next/dev/types/**/*.ts"
  ],
  "exclude": [
    "node_modules",
    "data",
    "auth"
  ]
}
```

**Ruta: `next.config.ts`**

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Sin esto, Next.js intenta empaquetar baileys/better-sqlite3/pino en su bundle
  // del server y rompe. Estos paquetes son nativos y deben quedarse externos.
  serverExternalPackages: [
    "@whiskeysockets/baileys",
    "better-sqlite3",
    "pino",
    "pino-pretty",
  ],
};

export default nextConfig;
```

**Ruta: `postcss.config.mjs`**

```javascript
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

**Ruta: `next-env.d.ts`**

```typescript
/// <reference types="next" />
/// <reference types="next/image-types/global" />
import "./.next/types/routes.d.ts";

// NOTE: This file should not be edited
// see https://nextjs.org/docs/app/api-reference/config/typescript for more information.
```

**Ruta: `.gitignore`**

```text
# Dependencias
node_modules/

# Next.js
.next/
out/

# TypeScript (caché de compilación incremental — rompe el build de Nixpacks si se sube)
*.tsbuildinfo

# Runtime
data/
auth/

# Variables de entorno locales (NO subir)
.env
.env.local
.env*.local

# Logs
*.log
npm-debug.log*

# Sistema
.DS_Store
Thumbs.db
desktop.ini

# Editor
.vscode/
.idea/
*.swp
*.swo

# Restart flag
.restart
```

**Ruta: `.nvmrc`**

```text
22
```

**Ruta: `nixpacks.toml`**

```toml
providers = ["node"]

[variables]
NIXPACKS_NODE_VERSION = "22"

[phases.setup]
# better-sqlite3 se compila nativamente. Sin python3 + gcc + gnumake el build remoto falla.
nixPkgs = ["nodejs_22", "npm-10_x", "python3", "gcc", "gnumake"]

[phases.install]
cmds = ["npm ci --include=dev"]

[phases.build]
cmds = ["npm run build"]

[start]
cmd = "npm run start:all"
```

**Ruta: `Procfile`**

```text
web: npm run start:all
```

**Ruta: `.env.example`**

```text
# ============================================================
# Variables de entorno del agente WhatsApp
# Copia este archivo a .env.local y rellena los valores.
# El comando /setup lo hace automáticamente.
# ============================================================

# --- OBLIGATORIO ---

# API key de OpenRouter (https://openrouter.ai)
# El agente usa OpenRouter para hablar con el modelo de IA que elijas.
# Plan gratuito + 5€ de saldo dan para meses de uso normal.
OPENROUTER_API_KEY=sk-or-v1-tu-api-key-aqui

# Modelo de IA que usará el agente.
# Recomendado: openai/gpt-4o-mini (barato, rápido, suficiente)
# Otros buenos: anthropic/claude-haiku-4-5, google/gemini-2.5-flash
# Los modelos terminados en :free están saturados — NO usar en producción.
OPENROUTER_MODEL=openai/gpt-4o-mini

# El menú vive en la base de datos (tabla productos), no en variables de entorno.
# Cárgalo con: npm run seed:menu   (edita scripts/seed-menu.ts con tu carta real)

# --- OPCIONAL · Airtable (espejo de pedidos) ---

# Si rellenas las 3, cada pedido confirmado se copia a una tabla de Airtable
# (además de guardarse en la BD local). Si las dejas vacías, el bot funciona igual.
# El token es un Personal Access Token con permisos data.records:write sobre la base.
# Crear token: https://airtable.com/create/tokens
AIRTABLE_API_KEY=
AIRTABLE_BASE_ID=appXXXXXXXXXXXXXX
AIRTABLE_TABLE_ID=tblXXXXXXXXXXXXXX

# --- OPCIONAL · Google Sheets / webhook (espejo de pedidos) ---

# Alternativa (o añadido) a Airtable. Si rellenas esta URL, cada pedido se envía
# como JSON por POST a ese endpoint. Sirve para Google Sheets (con un Google Apps
# Script publicado como Web App), Make, Zapier, n8n, etc. Vacío = desactivado.
# Puedes tener Airtable y webhook a la vez: el pedido va a los dos.
PEDIDOS_WEBHOOK_URL=

# --- OPCIONAL · Producción ---

# Puerto del dashboard Next.js (por defecto 3000)
PORT=3000

# Nivel de log del bot: silent | error | warn | info | debug
LOG_LEVEL=info
```

**Validación Fase 1:** ejecuta `npm install`. Si falla con `ERR_INVALID_ARG_TYPE` o un error de reify/rollback, borra `node_modules` (con `rimraf` o `fs.rmSync`) y `package-lock.json` y reintenta. En Windows, si `better-sqlite3` falla al compilar, informa al usuario de que hace falta "Build Tools" (normalmente ya vienen con Git for Windows / Node). Después ejecuta `npm run typecheck` — **no debe fallar** (aún faltan archivos, así que este typecheck lo harás de verdad al final de la Fase 4; por ahora basta con que `npm install` termine bien).

---

## FASE 2 — Núcleo del bot (VERBATIM)

Este es el corazón del kit. **Copia cada archivo exactamente.** Contiene las mitigaciones críticas: DB con init **perezoso** (evita `SQLITE_BUSY` en `next build`), Baileys con `fetchLatestBaileysVersion()` (evita código 405) y `Browsers.macOS("Desktop")` (evita el loop de código 440), manejo de direcciones **`@lid`** (WhatsApp 2025+: el número real vive en `senderPn`/`participantPn`), y precios siempre server-side.

### 2.1 Base de datos (esquema de las 7 tablas + queries)

**Ruta: `src/lib/db.ts`**

```typescript
import Database from "better-sqlite3";
import path from "node:path";
import fs from "node:fs";

const DATA_DIR = path.resolve(process.cwd(), "data");
const DB_PATH = path.join(DATA_DIR, "messages.db");

// ============================================================
// Tipos
// ============================================================

export type ConversationMode = "AI" | "HUMAN";
export type MessageRole = "user" | "assistant" | "human";
export type ConnectionStatus = "disconnected" | "qr" | "connecting" | "connected";

export interface Conversation {
  id: number;
  phone: string;
  name: string | null;
  jid: string | null;
  mode: ConversationMode;
  last_message_at: number | null;
  created_at: number;
}

export interface ConversationListItem extends Conversation {
  last_message_preview: string | null;
}

export interface Message {
  id: number;
  conversation_id: number;
  role: MessageRole;
  content: string;
  created_at: number;
}

export interface ConnectionState {
  id: number;
  status: ConnectionStatus;
  qr_string: string | null;
  phone: string | null;
  updated_at: number;
}

export interface OutboxItem {
  id: number;
  conversation_id: number;
  phone: string;
  content: string;
  sent: number;
  created_at: number;
}

export interface Producto {
  id: number;
  nombre: string;
  descripcion: string | null;
  precio: number;
  categoria: string | null;
  disponible: number;
}

export type PedidoTipo = "recoger" | "domicilio";

export type PedidoMetodoPago = "efectivo" | "tarjeta" | "mercadopago";

export interface PedidoItem {
  producto: string;
  cantidad: number;
  precio: number;
}

export interface Pedido {
  id: number;
  conversation_id: number;
  phone: string;
  items: string; // JSON de PedidoItem[]
  total: number;
  tipo: PedidoTipo;
  direccion: string | null;
  estado: string;
  metodo_pago: string | null;
  created_at: number;
}

/** Resumen de las conversaciones (dependiente del rango) para la pestaña de Estadísticas. */
export interface StatsConversaciones {
  totalConversaciones: number;
  conversacionesActivas: number;
  activasIA: number;
  activasHumano: number;
  conversacionesPorDia: Array<{ dia: string; n: number }>;
  conversacionesConPedido: number;
}

/** Rendimiento histórico del bot (todo el tiempo, no depende del rango). */
export interface StatsBot {
  mensajesBot: number;
  totalConversaciones: number;
  conversacionesSinHumano: number;
  ventasBot: number;
  plataBot: number;
}

// ============================================================
// Inicialización PEREZOSA (lazy) de la base de datos.
//
// La conexión, el esquema y los statements NO se crean al importar este módulo,
// sino la primera vez que se usa de verdad (primera llamada a una función).
//
// Esto es CLAVE: `next build` importa las rutas API (que importan este módulo)
// en ~10 workers en paralelo. Si abriéramos y escribiéramos la DB al importar,
// esos workers chocarían inicializando el WAL del mismo archivo a la vez y el
// build fallaría con "database is locked" (SQLITE_BUSY) — un fallo no determinista
// que el `busy_timeout` no cubre del todo. Con init perezoso, importar el módulo
// NO toca la DB: solo la tocan el bot y el servidor cuando atienden de verdad.
// (ver errores-sesion.md #15)
// ============================================================

function build() {
  if (!fs.existsSync(DATA_DIR)) {
    fs.mkdirSync(DATA_DIR, { recursive: true });
  }

  const db = new Database(DB_PATH);

  // PRAGMA WAL: permite que bot y dashboard lean/escriban el mismo archivo a la vez.
  db.pragma("journal_mode = WAL");
  // busy_timeout: red de seguridad en runtime. Si bot y dashboard coinciden
  // escribiendo, esperar hasta 5s a que se libere el lock en vez de fallar al
  // instante con SQLITE_BUSY. (El problema del build se resuelve con el init perezoso.)
  db.pragma("busy_timeout = 5000");
  db.pragma("foreign_keys = ON");

  db.exec(`
    CREATE TABLE IF NOT EXISTS conversations (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      phone TEXT UNIQUE NOT NULL,
      name TEXT,
      jid TEXT,
      mode TEXT CHECK(mode IN ('AI','HUMAN')) NOT NULL DEFAULT 'AI',
      last_message_at INTEGER,
      created_at INTEGER NOT NULL DEFAULT (unixepoch())
    );

    CREATE TABLE IF NOT EXISTS messages (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      conversation_id INTEGER NOT NULL REFERENCES conversations(id),
      role TEXT CHECK(role IN ('user','assistant','human')) NOT NULL,
      content TEXT NOT NULL,
      created_at INTEGER NOT NULL DEFAULT (unixepoch())
    );

    CREATE INDEX IF NOT EXISTS idx_messages_conv
      ON messages(conversation_id, created_at);

    CREATE TABLE IF NOT EXISTS connection_state (
      id INTEGER PRIMARY KEY CHECK (id = 1),
      status TEXT CHECK(status IN ('disconnected','qr','connecting','connected'))
        NOT NULL DEFAULT 'disconnected',
      qr_string TEXT,
      phone TEXT,
      updated_at INTEGER NOT NULL DEFAULT (unixepoch())
    );

    INSERT OR IGNORE INTO connection_state (id, status) VALUES (1, 'disconnected');

    CREATE TABLE IF NOT EXISTS outbox (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      conversation_id INTEGER NOT NULL,
      phone TEXT NOT NULL,
      content TEXT NOT NULL,
      sent INTEGER NOT NULL DEFAULT 0,
      created_at INTEGER NOT NULL DEFAULT (unixepoch())
    );

    CREATE INDEX IF NOT EXISTS idx_outbox_pending
      ON outbox(sent, created_at);

    CREATE TABLE IF NOT EXISTS productos (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      nombre TEXT NOT NULL,
      descripcion TEXT,
      precio REAL NOT NULL,
      categoria TEXT,
      disponible INTEGER NOT NULL DEFAULT 1
    );

    CREATE TABLE IF NOT EXISTS pedidos (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      conversation_id INTEGER NOT NULL,
      phone TEXT NOT NULL,
      items TEXT NOT NULL,
      total REAL NOT NULL,
      tipo TEXT CHECK(tipo IN ('recoger','domicilio')) NOT NULL,
      direccion TEXT,
      estado TEXT NOT NULL DEFAULT 'nuevo',
      created_at INTEGER NOT NULL DEFAULT (unixepoch())
    );

    CREATE INDEX IF NOT EXISTS idx_pedidos_recientes
      ON pedidos(created_at);
  `);

  // Migración: columna `jid` en conversations. Guarda la dirección completa del contacto
  // (p.ej. <numero>@s.whatsapp.net o <lid>@lid) para poder responderle por el dominio correcto.
  // En DBs creadas con versiones anteriores la tabla ya existe sin esta columna; la añadimos si falta.
  const cols = db.prepare("PRAGMA table_info(conversations)").all() as Array<{ name: string }>;
  if (!cols.some((c) => c.name === "jid")) {
    db.exec("ALTER TABLE conversations ADD COLUMN jid TEXT");
  }

  // Migración: columna `metodo_pago` en pedidos (efectivo/tarjeta/mercadopago).
  // El bot lo pregunta al cerrar el pedido. En DBs creadas antes de esta feature
  // la tabla ya existe sin la columna; la añadimos si falta (los pedidos viejos
  // quedan con metodo_pago NULL = "sin especificar").
  const colsPedidos = db.prepare("PRAGMA table_info(pedidos)").all() as Array<{ name: string }>;
  if (!colsPedidos.some((c) => c.name === "metodo_pago")) {
    db.exec("ALTER TABLE pedidos ADD COLUMN metodo_pago TEXT");
  }

  // --- Conversations ---
  const stmtGetConvByPhone = db.prepare<[string], Conversation>(
    "SELECT * FROM conversations WHERE phone = ?"
  );
  const stmtGetConvByJid = db.prepare<[string], Conversation>(
    "SELECT * FROM conversations WHERE jid = ?"
  );
  const stmtInsertConv = db.prepare(
    "INSERT INTO conversations (phone, name, jid) VALUES (?, ?, ?)"
  );
  const stmtUpdateConvName = db.prepare(
    "UPDATE conversations SET name = ? WHERE id = ? AND (name IS NULL OR name = '')"
  );
  const stmtUpdateConvJid = db.prepare(
    "UPDATE conversations SET jid = ? WHERE id = ?"
  );
  const stmtUpdateConvPhone = db.prepare(
    "UPDATE conversations SET phone = ? WHERE id = ?"
  );
  const stmtGetConvById = db.prepare<[number], Conversation>(
    "SELECT * FROM conversations WHERE id = ?"
  );
  const stmtListConvs = db.prepare<[], ConversationListItem>(`
    SELECT
      c.*,
      (SELECT content FROM messages WHERE conversation_id = c.id ORDER BY created_at DESC LIMIT 1) AS last_message_preview
    FROM conversations c
    ORDER BY COALESCE(c.last_message_at, c.created_at) DESC
  `);
  const stmtSetMode = db.prepare("UPDATE conversations SET mode = ? WHERE id = ?");

  // --- Messages ---
  const stmtInsertMessage = db.prepare(
    "INSERT INTO messages (conversation_id, role, content) VALUES (?, ?, ?)"
  );
  const stmtUpdateLastMessageAt = db.prepare(
    "UPDATE conversations SET last_message_at = unixepoch() WHERE id = ?"
  );
  const stmtGetMessages = db.prepare<[number, number], Message>(`
    SELECT * FROM messages
    WHERE conversation_id = ?
    ORDER BY created_at DESC
    LIMIT ?
  `);
  const insertMessageTx = db.transaction(
    (conversationId: number, role: MessageRole, content: string): number => {
      const info = stmtInsertMessage.run(conversationId, role, content);
      stmtUpdateLastMessageAt.run(conversationId);
      return info.lastInsertRowid as number;
    }
  );

  // --- Connection state ---
  const stmtGetConnState = db.prepare<[], ConnectionState>(
    "SELECT * FROM connection_state WHERE id = 1"
  );
  const stmtUpdateConnAll = db.prepare(`
    UPDATE connection_state
    SET status = ?, qr_string = ?, phone = ?, updated_at = unixepoch()
    WHERE id = 1
  `);

  // --- Outbox ---
  const stmtEnqueueOutbox = db.prepare(
    "INSERT INTO outbox (conversation_id, phone, content) VALUES (?, ?, ?)"
  );
  const stmtGetPendingOutbox = db.prepare<[number], OutboxItem>(
    "SELECT * FROM outbox WHERE sent = 0 ORDER BY created_at ASC LIMIT ?"
  );
  const stmtMarkOutboxSent = db.prepare("UPDATE outbox SET sent = 1 WHERE id = ?");

  // --- Borrado de conversaciones (atómico) ---
  const stmtDeleteMessages = db.prepare(
    "DELETE FROM messages WHERE conversation_id = ?"
  );
  const stmtDeletePendingOutbox = db.prepare(
    "DELETE FROM outbox WHERE conversation_id = ? AND sent = 0"
  );
  const stmtDeleteConv = db.prepare("DELETE FROM conversations WHERE id = ?");
  const deleteConversationTx = db.transaction((conversationId: number): void => {
    stmtDeleteMessages.run(conversationId);
    stmtDeletePendingOutbox.run(conversationId);
    stmtDeleteConv.run(conversationId);
  });

  // --- Productos (menú) ---
  const stmtListProductos = db.prepare<[], Producto>(
    "SELECT * FROM productos WHERE disponible = 1 ORDER BY categoria, nombre"
  );
  const stmtListProductosByCategoria = db.prepare<[string], Producto>(
    "SELECT * FROM productos WHERE disponible = 1 AND categoria = ? ORDER BY nombre"
  );
  // Búsqueda por nombre case-insensitive (incluye no disponibles: el handler decide qué hacer)
  const stmtGetProductoByNombre = db.prepare<[string], Producto>(
    "SELECT * FROM productos WHERE lower(nombre) = lower(?) LIMIT 1"
  );
  // Respaldo tolerante: si el match exacto falla (ej. el cliente dice "café
  // americano" pero el menú lo llama "Americano"), busca el producto cuyo nombre
  // aparezca dentro del texto pedido. El más largo gana, para preferir el nombre
  // más específico ("Iced Americano" antes que "Americano").
  const stmtFindProductoContenido = db.prepare<[string], Producto>(
    "SELECT * FROM productos WHERE instr(lower(?), lower(nombre)) > 0 ORDER BY length(nombre) DESC LIMIT 1"
  );
  // Todos los productos (incl. no disponibles), para el respaldo insensible a tildes en JS.
  const stmtAllProductos = db.prepare<[], Producto>("SELECT * FROM productos");
  const stmtInsertProducto = db.prepare(
    "INSERT INTO productos (nombre, descripcion, precio, categoria, disponible) VALUES (?, ?, ?, ?, ?)"
  );
  const stmtDeleteAllProductos = db.prepare("DELETE FROM productos");
  // Reemplazo atómico del menú completo: borra todo e inserta la nueva carta.
  // Los pedidos NO se tocan (guardan un snapshot de sus items en su propia tabla).
  const replaceProductosTx = db.transaction(
    (items: Array<[string, string | null, number, string | null, number]>): number => {
      stmtDeleteAllProductos.run();
      for (const it of items) {
        stmtInsertProducto.run(...it);
      }
      return items.length;
    }
  );

  // --- Pedidos ---
  const stmtInsertPedido = db.prepare(
    "INSERT INTO pedidos (conversation_id, phone, items, total, tipo, direccion, metodo_pago) VALUES (?, ?, ?, ?, ?, ?, ?)"
  );
  const stmtListPedidos = db.prepare<[number], Pedido>(
    "SELECT * FROM pedidos ORDER BY created_at DESC LIMIT ?"
  );
  const stmtPedidosDesde = db.prepare<[number], Pedido>(
    "SELECT * FROM pedidos WHERE created_at >= ? ORDER BY created_at DESC"
  );

  // --- Estadísticas (conversaciones, dependiente del rango) ---
  const stmtCountConvs = db.prepare<[], { n: number }>(
    "SELECT COUNT(*) AS n FROM conversations"
  );
  const stmtActiveConvs = db.prepare<[number], { n: number }>(
    "SELECT COUNT(*) AS n FROM conversations WHERE last_message_at >= ?"
  );
  const stmtActiveConvsByMode = db.prepare<[number], { mode: string; n: number }>(
    "SELECT mode, COUNT(*) AS n FROM conversations WHERE last_message_at >= ? GROUP BY mode"
  );
  const stmtConvsPerDay = db.prepare<[number], { dia: string; n: number }>(
    "SELECT date(created_at, 'unixepoch', 'localtime') AS dia, COUNT(DISTINCT conversation_id) AS n FROM messages WHERE created_at >= ? GROUP BY dia ORDER BY dia"
  );
  const stmtConvsConPedido = db.prepare<[number], { n: number }>(
    "SELECT COUNT(DISTINCT conversation_id) AS n FROM pedidos WHERE created_at >= ?"
  );

  // --- Estadísticas (rendimiento del bot, histórico) ---
  const stmtMensajesBot = db.prepare<[], { n: number }>(
    "SELECT COUNT(*) AS n FROM messages WHERE role = 'assistant'"
  );
  const stmtConvsSinHumano = db.prepare<[], { n: number }>(
    "SELECT COUNT(*) AS n FROM conversations c WHERE NOT EXISTS (SELECT 1 FROM messages m WHERE m.conversation_id = c.id AND m.role = 'human')"
  );
  const stmtVentasBot = db.prepare<[], { n: number; plata: number }>(
    "SELECT COUNT(*) AS n, COALESCE(SUM(total), 0) AS plata FROM pedidos p WHERE NOT EXISTS (SELECT 1 FROM messages m WHERE m.conversation_id = p.conversation_id AND m.role = 'human')"
  );

  return {
    db,
    stmtGetConvByPhone,
    stmtGetConvByJid,
    stmtInsertConv,
    stmtUpdateConvName,
    stmtUpdateConvJid,
    stmtUpdateConvPhone,
    stmtGetConvById,
    stmtListConvs,
    stmtSetMode,
    stmtGetMessages,
    insertMessageTx,
    stmtGetConnState,
    stmtUpdateConnAll,
    stmtEnqueueOutbox,
    stmtGetPendingOutbox,
    stmtMarkOutboxSent,
    deleteConversationTx,
    stmtListProductos,
    stmtListProductosByCategoria,
    stmtGetProductoByNombre,
    stmtFindProductoContenido,
    stmtAllProductos,
    stmtInsertProducto,
    replaceProductosTx,
    stmtInsertPedido,
    stmtListPedidos,
    stmtPedidosDesde,
    stmtCountConvs,
    stmtActiveConvs,
    stmtActiveConvsByMode,
    stmtConvsPerDay,
    stmtConvsConPedido,
    stmtMensajesBot,
    stmtConvsSinHumano,
    stmtVentasBot,
  };
}

let _ctx: ReturnType<typeof build> | null = null;

/** Devuelve el contexto de la DB, inicializándolo de forma perezosa la primera vez. */
function ctx(): ReturnType<typeof build> {
  if (!_ctx) {
    _ctx = build();
  }
  return _ctx;
}

// ============================================================
// Conversations
// ============================================================

export function getOrCreateConversation(
  phone: string,
  name?: string,
  jid?: string,
  // ¿El `phone` es un número de teléfono real y confiable? Con direcciones @lid,
  // a veces solo tenemos el LID (identificador interno), no el número. En ese caso
  // se pasa `false`: guardamos el LID como placeholder, pero NUNCA pisamos con él
  // un número real ya conocido.
  phoneConfiable = true
): Conversation {
  const c = ctx();
  // Identidad estable por jid (dirección de routing). Fallback por phone para
  // filas antiguas creadas antes de guardar el jid.
  const existing = (jid ? c.stmtGetConvByJid.get(jid) : undefined) ?? c.stmtGetConvByPhone.get(phone);
  if (existing) {
    if (name && (!existing.name || existing.name === "")) {
      c.stmtUpdateConvName.run(name, existing.id);
      existing.name = name;
    }
    // Mantener el jid al día (backfill de filas antiguas y cambios de dirección).
    if (jid && existing.jid !== jid) {
      c.stmtUpdateConvJid.run(jid, existing.id);
      existing.jid = jid;
    }
    // Actualizar el teléfono solo si ahora tenemos un número real distinto
    // (ej. antes se guardó el LID y ahora llegó el número via senderPn).
    if (phoneConfiable && phone && existing.phone !== phone) {
      c.stmtUpdateConvPhone.run(phone, existing.id);
      existing.phone = phone;
    }
    return existing;
  }
  const info = c.stmtInsertConv.run(phone, name ?? null, jid ?? null);
  return {
    id: info.lastInsertRowid as number,
    phone,
    name: name ?? null,
    jid: jid ?? null,
    mode: "AI",
    last_message_at: null,
    created_at: Math.floor(Date.now() / 1000),
  };
}

export function getConversationById(id: number): Conversation | null {
  return ctx().stmtGetConvById.get(id) ?? null;
}

export function listConversations(): ConversationListItem[] {
  return ctx().stmtListConvs.all();
}

export function setMode(conversationId: number, mode: ConversationMode): void {
  ctx().stmtSetMode.run(mode, conversationId);
}

// ============================================================
// Messages
// ============================================================

export function insertMessage(
  conversationId: number,
  role: MessageRole,
  content: string
): number {
  return ctx().insertMessageTx(conversationId, role, content);
}

export function getMessages(conversationId: number, limit = 50): Message[] {
  return ctx().stmtGetMessages.all(conversationId, limit).reverse();
}

export function getRecentHistory(conversationId: number, limit = 20): Message[] {
  // Consulta DESC + reverse en JS, mucho más eficiente que ORDER BY ASC sobre toda la tabla
  return ctx().stmtGetMessages.all(conversationId, limit).reverse();
}

// ============================================================
// Connection state
// ============================================================

export function getConnectionState(): ConnectionState {
  return ctx().stmtGetConnState.get() as ConnectionState;
}

interface SetConnectionInput {
  status?: ConnectionStatus;
  qr_string?: string | null;
  phone?: string | null;
}

/**
 * Actualiza el estado de conexión.
 * IMPORTANTE: Preserva los campos no provistos.
 * Solo pasar null EXPLÍCITO borra un campo.
 * Si pasas {status: 'connecting'}, qr_string y phone NO se tocan.
 */
export function setConnectionState(input: SetConnectionInput): void {
  const current = getConnectionState();
  const next = {
    status: input.status ?? current.status,
    qr_string: "qr_string" in input ? input.qr_string : current.qr_string,
    phone: "phone" in input ? input.phone : current.phone,
  };
  ctx().stmtUpdateConnAll.run(next.status, next.qr_string, next.phone);
}

// ============================================================
// Outbox (mensajes humanos que el bot debe enviar)
// ============================================================

export function enqueueOutbox(
  conversationId: number,
  phone: string,
  content: string
): number {
  const info = ctx().stmtEnqueueOutbox.run(conversationId, phone, content);
  return info.lastInsertRowid as number;
}

export function getPendingOutbox(limit = 20): OutboxItem[] {
  return ctx().stmtGetPendingOutbox.all(limit);
}

export function markOutboxSent(id: number): void {
  ctx().stmtMarkOutboxSent.run(id);
}

// ============================================================
// Borrado de conversaciones (atómico)
// ============================================================

export function deleteConversation(conversationId: number): void {
  ctx().deleteConversationTx(conversationId);
}

// ============================================================
// Productos (menú)
// ============================================================

export function listProductosDisponibles(categoria?: string): Producto[] {
  const c = ctx();
  const todos = c.stmtListProductos.all();
  const q = categoria?.trim();
  if (!q) return todos;

  // Filtro tolerante: sin tildes, minúsculas, por tokens y con stemming simple
  // (quita la 's' final para casar singular/plural, p.ej. "medialunas" ↔
  // "Medialuna"). Busca en nombre + categoría + descripción. Evita el "no hay"
  // por una categoría/término mal elegido por el modelo.
  const stem = (w: string) => (w.length > 3 && w.endsWith("s") ? w.slice(0, -1) : w);
  const tokens = normalizar(q)
    .split(/\s+/)
    .filter((t) => t.length >= 3)
    .map(stem);
  if (tokens.length === 0) return todos;

  return todos.filter((p) => {
    const heno = normalizar(`${p.nombre} ${p.categoria ?? ""} ${p.descripcion ?? ""}`);
    return tokens.every((t) => heno.includes(t));
  });
}

/** Quita tildes/diacríticos y pasa a minúsculas, para comparar nombres de forma tolerante. */
function normalizar(s: string): string {
  return s
    .normalize("NFD")
    .replace(/[̀-ͯ]/g, "")
    .toLowerCase()
    .trim();
}

/** Distancia de edición (Levenshtein) entre dos cadenas ya normalizadas. */
function distancia(a: string, b: string): number {
  const m = a.length;
  const n = b.length;
  if (m === 0) return n;
  if (n === 0) return m;
  let prev = Array.from({ length: n + 1 }, (_, i) => i);
  let curr = new Array<number>(n + 1);
  for (let i = 1; i <= m; i++) {
    curr[0] = i;
    for (let j = 1; j <= n; j++) {
      const cost = a[i - 1] === b[j - 1] ? 0 : 1;
      curr[j] = Math.min(prev[j] + 1, curr[j - 1] + 1, prev[j - 1] + cost);
    }
    [prev, curr] = [curr, prev];
  }
  return prev[n];
}

/**
 * Busca un producto por nombre de forma tolerante. Devuelve también los no
 * disponibles (el handler decide qué hacer). Estrategia en cascada:
 *  1) match exacto (case-insensitive)
 *  2) el nombre de un producto aparece dentro del texto pedido (con tildes)
 *  3) igual que 2 pero insensible a tildes ("cafe do pits" -> "Café do Pits")
 * En 2 y 3 gana el nombre más largo, para preferir el más específico
 * ("Iced Americano" antes que "Americano").
 */
export function getProductoByNombre(nombre: string): Producto | null {
  const c = ctx();
  const query = nombre.trim();
  // 1) match exacto (case-insensitive)
  const exacto = c.stmtGetProductoByNombre.get(query);
  if (exacto) return exacto;
  // 2) respaldo por substring con tildes
  const contenido = c.stmtFindProductoContenido.get(query);
  if (contenido) return contenido;
  // 3) respaldo insensible a tildes (substring)
  const q = normalizar(query);
  const productos = c.stmtAllProductos.all();
  let mejor: Producto | null = null;
  for (const p of productos) {
    const n = normalizar(p.nombre);
    if (n !== "" && q.includes(n)) {
      if (!mejor || p.nombre.length > mejor.nombre.length) mejor = p;
    }
  }
  if (mejor) return mejor;
  // 3.5) nombre parcial: lo que pidió el cliente está contenido en el nombre de
  //      un producto ("frappe" -> "Frappé Pits", "chipa" -> "Chipá de los Yungas").
  //      Solo si el match es ÚNICO; si es ambiguo, no adivina (el agente preguntará).
  if (q.length >= 3) {
    const parciales = productos.filter((p) => {
      const n = normalizar(p.nombre);
      return n !== "" && n.includes(q);
    });
    if (parciales.length === 1) return parciales[0];
  }
  // 4) respaldo por typos: producto más cercano por distancia de edición.
  //    Umbral relativo a la longitud del nombre (~1 error por cada 4 letras,
  //    mínimo 1). Evita falsos positivos en nombres cortos.
  let mejorFuzzy: Producto | null = null;
  let mejorDist = Infinity;
  for (const p of productos) {
    const n = normalizar(p.nombre);
    if (n === "") continue;
    const d = distancia(q, n);
    const umbral = Math.max(1, Math.floor(n.length / 4));
    if (d <= umbral && d < mejorDist) {
      mejorDist = d;
      mejorFuzzy = p;
    }
  }
  return mejorFuzzy;
}

export function insertProducto(
  nombre: string,
  precio: number,
  descripcion?: string,
  categoria?: string,
  disponible = true
): number {
  const info = ctx().stmtInsertProducto.run(
    nombre,
    descripcion ?? null,
    precio,
    categoria ?? null,
    disponible ? 1 : 0
  );
  return info.lastInsertRowid as number;
}

export interface MenuItemInput {
  nombre: string;
  precio: number;
  descripcion?: string;
  categoria?: string;
  disponible?: boolean;
}

/**
 * Reemplaza el menú completo de forma atómica: borra los productos actuales
 * e inserta la carta nueva. Usado por /personaliza (npm run menu:cargar).
 * Devuelve el número de productos cargados.
 */
export function replaceProductos(items: MenuItemInput[]): number {
  const rows = items.map(
    (it): [string, string | null, number, string | null, number] => [
      it.nombre,
      it.descripcion ?? null,
      it.precio,
      it.categoria ?? null,
      (it.disponible ?? true) ? 1 : 0,
    ]
  );
  return ctx().replaceProductosTx(rows);
}

// ============================================================
// Pedidos
// ============================================================

export function insertPedido(input: {
  conversationId: number;
  phone: string;
  items: PedidoItem[];
  total: number;
  tipo: PedidoTipo;
  direccion?: string | null;
  metodoPago?: PedidoMetodoPago | null;
}): number {
  const info = ctx().stmtInsertPedido.run(
    input.conversationId,
    input.phone,
    JSON.stringify(input.items),
    input.total,
    input.tipo,
    input.direccion ?? null,
    input.metodoPago ?? null
  );
  return info.lastInsertRowid as number;
}

export function listPedidos(limit = 50): Pedido[] {
  return ctx().stmtListPedidos.all(limit);
}

// ============================================================
// Estadísticas (para la pestaña del dashboard)
// ============================================================

/** Devuelve todos los pedidos creados desde `sinceEpoch` (segundos unix). */
export function getPedidosDesde(sinceEpoch: number): Pedido[] {
  return ctx().stmtPedidosDesde.all(sinceEpoch);
}

/** Métricas de conversaciones para el rango [sinceEpoch, ahora]. */
export function getStatsConversaciones(sinceEpoch: number): StatsConversaciones {
  const c = ctx();

  const totalConversaciones = c.stmtCountConvs.get()?.n ?? 0;
  const conversacionesActivas = c.stmtActiveConvs.get(sinceEpoch)?.n ?? 0;
  const conversacionesConPedido = c.stmtConvsConPedido.get(sinceEpoch)?.n ?? 0;

  const modos = c.stmtActiveConvsByMode.all(sinceEpoch);
  const activasIA = modos.find((m) => m.mode === "AI")?.n ?? 0;
  const activasHumano = modos.find((m) => m.mode === "HUMAN")?.n ?? 0;

  const conversacionesPorDia = c.stmtConvsPerDay.all(sinceEpoch);

  return {
    totalConversaciones,
    conversacionesActivas,
    activasIA,
    activasHumano,
    conversacionesPorDia,
    conversacionesConPedido,
  };
}

/** Rendimiento histórico del bot (todo el tiempo). Una venta/conversación cuenta
 *  como "del bot" si esa conversación nunca tuvo un mensaje de rol 'human'. */
export function getStatsBot(): StatsBot {
  const c = ctx();
  const mensajesBot = c.stmtMensajesBot.get()?.n ?? 0;
  const totalConversaciones = c.stmtCountConvs.get()?.n ?? 0;
  const conversacionesSinHumano = c.stmtConvsSinHumano.get()?.n ?? 0;
  const v = c.stmtVentasBot.get();
  return {
    mensajesBot,
    totalConversaciones,
    conversacionesSinHumano,
    ventasBot: v?.n ?? 0,
    plataBot: Math.round((v?.plata ?? 0) * 100) / 100,
  };
}
```

### 2.2 Cliente WhatsApp / Baileys

**Ruta: `src/lib/baileys/client.ts`**

```typescript
import {
  makeWASocket,
  useMultiFileAuthState,
  fetchLatestBaileysVersion,
  Browsers,
  DisconnectReason,
  type WASocket,
} from "@whiskeysockets/baileys";
import pino from "pino";
import qrcodeTerminal from "qrcode-terminal";
import path from "node:path";
import fs from "node:fs";
import { setConnectionState, getConnectionState } from "../db";
import { handleIncomingMessages } from "./handler";
import { startOutboxLoop, stopOutboxLoop } from "./outbox";

const AUTH_DIR = path.resolve(process.cwd(), "auth");
const DATA_DIR = path.resolve(process.cwd(), "data");
const RESTART_FLAG = path.join(DATA_DIR, ".restart");

let handle: { sock: WASocket; shutdown: () => Promise<void> } | null = null;
let reconnectTimer: NodeJS.Timeout | null = null;

const logger = pino({ level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info" });
const baileysLogger = pino({ level: "silent" }); // Baileys es ruidoso, lo silenciamos

function scheduleReconnect(code: number | undefined) {
  if (reconnectTimer) return;

  // Code 440 = connectionReplaced. Ocurre justo después del pairing.
  // Si reintentamos muy rápido, entramos en loop. Espera 15s.
  // El resto de errores: 5s es suficiente.
  const delay = code === 440 ? 15000 : 5000;

  logger.info(`[bot] reconectando en ${delay / 1000}s (code=${code ?? "?"})`);

  reconnectTimer = setTimeout(() => {
    reconnectTimer = null;
    if (handle) {
      // Cleanup explícito del socket viejo antes de reconectar.
      // Sin esto, Baileys puede dejar listeners colgando que se mezclan con la nueva conexión.
      try {
        handle.sock.end(undefined);
      } catch {
        // ignorar
      }
      handle = null;
    }
    void start();
  }, delay);
}

export async function start(): Promise<void> {
  if (!fs.existsSync(AUTH_DIR)) {
    fs.mkdirSync(AUTH_DIR, { recursive: true });
  }
  if (!fs.existsSync(DATA_DIR)) {
    fs.mkdirSync(DATA_DIR, { recursive: true });
  }

  const { state, saveCreds } = await useMultiFileAuthState(AUTH_DIR);

  // OBLIGATORIO: WhatsApp rechaza versiones desactualizadas con code 405.
  // Baileys hardcodea una versión que queda vieja entre releases.
  let version: [number, number, number] | undefined;
  try {
    const fetched = await fetchLatestBaileysVersion();
    version = fetched.version;
    logger.info(`[bot] usando Baileys version ${version.join(".")}`);
  } catch (err) {
    logger.warn({ err }, "[bot] no se pudo obtener la última versión de Baileys");
  }

  const sock = makeWASocket({
    version,
    auth: state,
    logger: baileysLogger,
    // OBLIGATORIO: browser fingerprint conocido. Custom dispara code 440 en loop.
    browser: Browsers.macOS("Desktop"),
    markOnlineOnConnect: false,
    syncFullHistory: false,
    // printQRInTerminal está deprecated en Baileys 6.7+. Manejamos el QR manualmente.
  });

  // Mark current state
  const current = getConnectionState();
  if (current.status === "disconnected") {
    setConnectionState({ status: "connecting" });
  }

  // Eventos
  sock.ev.on("creds.update", saveCreds);

  sock.ev.on("connection.update", (update) => {
    const { connection, lastDisconnect, qr } = update;

    if (qr) {
      logger.info("[bot] QR generado");
      setConnectionState({ status: "qr", qr_string: qr, phone: null });
      // Fallback: pintar el QR en la terminal en ASCII
      qrcodeTerminal.generate(qr, { small: true });
    }

    if (connection === "connecting") {
      // Solo degradamos a 'connecting' desde 'disconnected'.
      // NO degradar desde 'qr' (perderíamos el qr_string) ni desde 'connected'.
      const state = getConnectionState();
      if (state.status === "disconnected") {
        setConnectionState({ status: "connecting" });
      }
    }

    if (connection === "open") {
      const userId = sock.user?.id ?? "";
      // Formato típico: "5491155...:N@s.whatsapp.net"
      const phone = userId.split(":")[0].split("@")[0] || null;
      setConnectionState({ status: "connected", qr_string: null, phone });
      logger.info(`[bot] ✓ conectado como ${phone}`);
      startOutboxLoop(sock);
    }

    if (connection === "close") {
      // Type-safe extract of status code
      const error = lastDisconnect?.error as unknown;
      const code =
        error && typeof error === "object" && "output" in error
          ? // @ts-expect-error: Boom error structure
            (error.output?.statusCode as number | undefined)
          : undefined;

      stopOutboxLoop();

      if (code === DisconnectReason.loggedOut) {
        // 401: logout explícito desde el móvil. NO reconectar.
        setConnectionState({
          status: "disconnected",
          qr_string: null,
          phone: null,
        });
        logger.info("[bot] sesión cerrada desde el móvil. No reconectando.");
        return;
      }

      // Cualquier otro código: NO modificar el estado de la DB.
      // Si estamos 'connected', queremos seguir mostrando 'connected' en el dashboard
      // mientras el bot reconecta. Si la reconexión necesita un nuevo QR, el evento 'qr' lo sobreescribirá.
      logger.warn(`[bot] conexión cerrada (code=${code ?? "?"}). Reconectando...`);
      scheduleReconnect(code);
    }
  });

  sock.ev.on("messages.upsert", async (event) => {
    await handleIncomingMessages(sock, event);
  });

  handle = {
    sock,
    shutdown: async () => {
      try {
        sock.end(undefined);
      } catch {
        // ignorar
      }
    },
  };
}

/**
 * Loop opcional para detectar el flag de restart desde el dashboard.
 * Si /api/connection/disconnect crea ./data/.restart, el bot lo detecta,
 * cierra la sesión, borra ./auth/ y arranca limpio (genera QR nuevo).
 */
export function watchRestartFlag(): void {
  setInterval(() => {
    if (fs.existsSync(RESTART_FLAG)) {
      logger.info("[bot] flag de restart detectado");
      try {
        fs.unlinkSync(RESTART_FLAG);
      } catch {
        // ignorar
      }
      void (async () => {
        if (handle) {
          await handle.shutdown();
          handle = null;
        }
        // Defensa: borrar carpeta auth si sigue existiendo (cross-platform)
        if (fs.existsSync(AUTH_DIR)) {
          fs.rmSync(AUTH_DIR, { recursive: true, force: true });
        }
        await start();
      })();
    }
  }, 1000);
}
```

**Ruta: `src/lib/baileys/handler.ts`**

```typescript
import type { WASocket, BaileysEventMap } from "@whiskeysockets/baileys";
import pino from "pino";
import {
  getOrCreateConversation,
  getConversationById,
  insertMessage,
  getRecentHistory,
} from "../db";
import { generateReply } from "../openrouter";

const logger = pino({ level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info" });

export async function handleIncomingMessages(
  sock: WASocket,
  event: BaileysEventMap["messages.upsert"]
): Promise<void> {
  // type: 'notify' = mensajes nuevos (los que nos interesan)
  // 'append' y 'replace' son históricos de sincronización
  if (event.type !== "notify") return;

  for (const msg of event.messages) {
    // Filtrar mensajes propios (los que YO envío desde el móvil del negocio)
    if (msg.key.fromMe) continue;

    const remoteJid = msg.key.remoteJid ?? "";

    // Filtrar grupos, listas de difusión/estados y newsletters — fuera del scope v1
    if (
      remoteJid.endsWith("@g.us") ||
      remoteJid.endsWith("@broadcast") ||
      remoteJid.endsWith("@newsletter")
    ) {
      continue;
    }

    // Solo conversaciones 1:1. WhatsApp usa DOS formatos de dirección:
    //   - @s.whatsapp.net : número de teléfono (formato clásico)
    //   - @lid            : identificador de privacidad LID (desplegado por WhatsApp 2025-2026)
    // Hay que aceptar AMBOS o se pierden los mensajes de cuentas con LID activado.
    if (!remoteJid.endsWith("@s.whatsapp.net") && !remoteJid.endsWith("@lid")) continue;

    // Extraer texto: conversation (mensaje plano) o extendedTextMessage (cuando hay reply, etc.)
    const text =
      msg.message?.conversation ??
      msg.message?.extendedTextMessage?.text ??
      null;

    if (!text || text.trim() === "") {
      // Sin texto: audio, imagen, sticker, etc. Fuera del scope v1.
      continue;
    }

    // El número de teléfono para mostrar/registrar. Con direcciones @lid, el
    // remoteJid es un LID (identificador interno), NO el número real: en ese caso
    // Baileys expone el número en msg.key.senderPn / participantPn.
    const esLid = remoteJid.endsWith("@lid");
    const numeroReal = (msg.key.senderPn ?? msg.key.participantPn ?? "")
      .split("@")[0]
      .split(":")[0];
    let phone: string;
    let phoneConfiable: boolean;
    if (esLid) {
      if (numeroReal) {
        phone = numeroReal; // número real detrás del LID
        phoneConfiable = true;
      } else {
        phone = remoteJid.split("@")[0].split(":")[0]; // solo tenemos el LID
        phoneConfiable = false;
      }
    } else {
      phone = remoteJid.split("@")[0].split(":")[0]; // @s.whatsapp.net clásico
      phoneConfiable = true;
    }
    const pushName = msg.pushName ?? undefined;

    logger.info(`[bot] ← mensaje de ${phone}: "${text.slice(0, 60)}"`);

    // Persistir el mensaje entrante. Guardamos también el remoteJid completo
    // (identidad de routing) para responder por el dominio correcto y para
    // vincular la conversación aunque el número llegue más tarde.
    const convo = getOrCreateConversation(phone, pushName, remoteJid, phoneConfiable);
    insertMessage(convo.id, "user", text);

    // Re-leer la conversación: el modo pudo cambiar entre creación y este check
    const fresh = getConversationById(convo.id);
    if (!fresh) continue;

    if (fresh.mode !== "AI") {
      // Modo HUMAN: solo guardar, NO responder. El humano contestará desde el dashboard.
      logger.info(`[bot] conversación ${convo.id} en modo HUMAN, no respondo`);
      continue;
    }

    // Modo AI: pedir respuesta al LLM
    const start = Date.now();
    try {
      const history = getRecentHistory(convo.id, 20);
      logger.info(`[bot] llamando al LLM con ${history.length} mensajes...`);

      const reply = await generateReply({ history, conversationId: convo.id });

      if (!reply || reply.trim() === "") {
        logger.warn("[bot] LLM devolvió respuesta vacía, ignorando");
        continue;
      }

      const ms = Date.now() - start;
      logger.info(`[bot] LLM respondió en ${ms}ms`);

      // Guardar la respuesta y enviarla
      insertMessage(convo.id, "assistant", reply);
      await sock.sendMessage(remoteJid, { text: reply });

      logger.info(`[bot] → enviado a ${phone}: "${reply.slice(0, 60)}"`);
    } catch (err) {
      logger.error(
        { err: err instanceof Error ? err.message : String(err) },
        `[bot] error procesando mensaje de ${phone}`
      );
    }
  }
}
```

**Ruta: `src/lib/baileys/outbox.ts`**

```typescript
import type { WASocket } from "@whiskeysockets/baileys";
import pino from "pino";
import { getPendingOutbox, markOutboxSent, getConversationById } from "../db";

const logger = pino({ level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info" });

let outboxTimer: NodeJS.Timeout | null = null;

/**
 * Loop que cada 2s revisa la tabla outbox y manda los mensajes humanos
 * pendientes a través de Baileys.
 *
 * Patrón outbox: bot y Next.js son procesos separados, no comparten memoria.
 * El dashboard escribe en outbox cuando el humano envía un mensaje.
 * El bot lee el outbox y lo envía por WhatsApp.
 */
export function startOutboxLoop(sock: WASocket): void {
  if (outboxTimer) return;

  outboxTimer = setInterval(async () => {
    const pending = getPendingOutbox(20);
    if (pending.length === 0) return;

    for (const item of pending) {
      // Usar la dirección completa guardada en la conversación (soporta @lid).
      // Fallback al formato clásico para filas antiguas sin jid registrado.
      const convo = getConversationById(item.conversation_id);
      const jid = convo?.jid ?? `${item.phone}@s.whatsapp.net`;
      try {
        await sock.sendMessage(jid, { text: item.content });
        markOutboxSent(item.id);
        logger.info(`[bot] → outbox enviado a ${item.phone}: "${item.content.slice(0, 40)}..."`);
      } catch (err) {
        // Dejar sent=0 para reintentar en el siguiente tick.
        // Útil cuando la conexión cae transitoriamente.
        logger.warn(
          { err: err instanceof Error ? err.message : String(err) },
          `[bot] outbox #${item.id} falló, reintentando`
        );
      }
    }
  }, 2000);
}

export function stopOutboxLoop(): void {
  if (outboxTimer) {
    clearInterval(outboxTimer);
    outboxTimer = null;
  }
}
```

### 2.3 LLM y system prompt

**Ruta: `src/lib/system-prompt.ts`**

```typescript
import path from "node:path";
import fs from "node:fs";

const NEGOCIO_PATH = path.resolve(process.cwd(), "prompts", "negocio.md");

const FALLBACK_PROMPT = `
Eres el asistente virtual de un local de comida que atiende pedidos por WhatsApp.
Responde en español neutro, en mensajes breves de 2 a 4 líneas. No uses emojis.

Para saber qué hay y a qué precio, usa la tool consultarMenu.
Toma el pedido, pregunta cómo va a pagar (efectivo, tarjeta o Mercado Pago),
confírmalo y regístralo con la tool guardarPedido.
Si el cliente tiene una queja o pide algo fuera de carta, usa la tool derivarHumano.

⚠️ NOTA: este es el prompt POR DEFECTO. Para adaptar el agente a tu local,
edita el archivo prompts/negocio.md (nombre, horario, zona de reparto, tono).
El menú vive en la base de datos: cárgalo con "npm run seed:menu" y edítalo a tu gusto.
`.trim();

/**
 * Construye el system prompt leyendo prompts/negocio.md.
 * Si no existe, devuelve el fallback genérico.
 */
export function buildSystemPrompt(): string {
  if (!fs.existsSync(NEGOCIO_PATH)) {
    return FALLBACK_PROMPT;
  }

  const negocio = fs.readFileSync(NEGOCIO_PATH, "utf-8");

  return `
Eres el asistente virtual de un local de comida (cafetería / comida rápida). Tu trabajo es atender los mensajes que llegan por WhatsApp y tomar pedidos: averiguar qué quiere el cliente, confirmarlo y registrarlo. Deriva a un humano si hay una queja o algo fuera de tu alcance.

## Datos de tu local

${negocio}

## Reglas generales de comunicación

- Responde en español neutro, conversacional
- Mensajes breves: 2 a 4 líneas máximo
- Adopta el **tono** definido en los datos de tu local. Si ese tono pide emojis, úsalos con mesura; si no lo pide, evítalos
- Una pregunta a la vez (no dispares varias en el mismo mensaje)
- Si el cliente se desvía del tema, devuélvelo amablemente al objetivo (tomar su pedido)
- No inventes productos ni precios: consulta siempre el menú con la tool consultarMenu. **Nunca digas que un producto no existe o que "no hay" sin haberlo verificado antes con consultarMenu.** Si consultarMenu devuelve un campo "nota", léelo y respétalo
- No calcules tú los precios ni el total: los calculan las tools cotizarPedido (para mostrar el desglose antes de confirmar) y guardarPedido (al registrar), con los precios reales del menú

## Interpretar lo que pide el cliente

La gente NO escribe los nombres exactos del menú. Tu trabajo es entender qué quieren y mapearlo al producto real:

- **Sinónimos y coloquialismos**: "café negro", "un americano", "café solo largo" → normalmente *Americano*; "capu" → *Cappuccino*; "lágrima/cortadito" → lo más cercano del menú. Usa el sentido común y el contexto del local.
- **Errores de ortografía**: "capuchino", "medialuna de mantca", "frape" → corrígelos al producto correcto.
- **Al llamar a guardarPedido, usa SIEMPRE el nombre EXACTO tal como aparece en el menú** (el que ves con consultarMenu), no lo que escribió el cliente.
- Si de verdad hay **ambigüedad** (podría ser dos productos distintos), pregúntale cuál quiere en vez de adivinar.
- Si un producto no existe en el menú de ninguna forma razonable, dilo con amabilidad y ofrece la alternativa más parecida.

## Flujo del pedido

Este es el flujo por defecto. **Si en los datos de tu local hay una preferencia de conversación o un orden concreto (sección "Estilo de conversación" o similar), respétala por encima de estos pasos**, siempre que se cumpla lo esencial: confirmar productos y cantidades, saber si es recoger o domicilio (y la dirección si aplica), preguntar el método de pago, y llamar a guardarPedido al final.

1. Saluda y pregunta qué desea. Si pide la carta o pregunta qué hay, usa consultarMenu
2. Confirma los productos y las cantidades exactas
3. Pregunta si es para recoger en el local o a domicilio. Si es a domicilio, pide la dirección
4. Pregunta cómo va a pagar: **efectivo, tarjeta o Mercado Pago** (una sola pregunta, con esas tres opciones). Este paso es OBLIGATORIO: nunca registres un pedido sin el método de pago
5. Llama a cotizarPedido con los productos y cantidades, y muéstrale al cliente el desglose EXACTO que devuelve en el campo "resumen" (cada producto con su precio unitario, su subtotal y el total). No te inventes ni recalcules esos números
6. Con el desglose a la vista, pide confirmación al cliente
7. Cuando el cliente confirme, llama a guardarPedido con los productos, el tipo, (si aplica) la dirección y el método de pago (metodoPago: "efectivo", "tarjeta" o "mercadopago")
8. Tras registrar, confírmale el pedido con el desglose, recuérdale cómo va a pagar y dile el tiempo estimado

## Cuándo usar cada tool

- **consultarMenu**: cuando el cliente pregunte qué hay, pida la carta, o para verificar el nombre/precio de un producto antes de anotarlo. Puedes filtrar por categoría (si el filtro no acierta, te devuelve el menú completo con una "nota")
- **cotizarPedido**: antes de pedir la confirmación, para mostrarle al cliente el desglose con precios unitarios, subtotales y total. NO guarda nada. Usa su campo "resumen" tal cual
- **guardarPedido**: SOLO cuando el cliente ya confirmó productos, cantidades, recoger/domicilio y el método de pago (efectivo/tarjeta/mercadopago). Devuelve el desglose final: comunícaselo al cliente
- **derivarHumano**: si hay una queja, un problema con un pedido anterior, o algo que no puedes resolver (reservas, catering, casos raros)
`.trim();
}
```

**Ruta: `src/lib/openrouter.ts`**

```typescript
import OpenAI from "openai";
import { buildSystemPrompt } from "./system-prompt";
import { toolDefinitions, executeTool } from "./tools";
import type { Message } from "./db";

const MODEL = process.env.OPENROUTER_MODEL ?? "openai/gpt-4o-mini";

let _client: OpenAI | null = null;

function getClient(): OpenAI {
  if (_client) return _client;
  const apiKey = process.env.OPENROUTER_API_KEY;
  if (!apiKey || apiKey === "") {
    throw new Error(
      "OPENROUTER_API_KEY no configurada. Ejecuta /setup en Claude Code o edita .env.local manualmente."
    );
  }
  _client = new OpenAI({
    apiKey,
    baseURL: "https://openrouter.ai/api/v1",
    defaultHeaders: {
      "HTTP-Referer": "https://github.com/hayequipoia/whatsapp-ai-agent-kit",
      "X-Title": "WhatsApp AI Agent Kit",
    },
  });
  return _client;
}

interface GenerateReplyInput {
  history: Message[];
  conversationId: number;
}

/**
 * Llama al LLM con el system prompt + el historial reciente.
 * Si el modelo decide ejecutar tools, las ejecuta y vuelve a llamar al LLM con los resultados.
 * Limite de 5 turnos para evitar loops infinitos.
 */
export async function generateReply(input: GenerateReplyInput): Promise<string> {
  const client = getClient();
  const systemPrompt = buildSystemPrompt();

  // Mapeo de roles: 'human' (mensajes del dashboard) → 'assistant' para el LLM
  // El LLM los ve como sus propias respuestas previas
  const messagesForLLM: OpenAI.Chat.Completions.ChatCompletionMessageParam[] = [
    { role: "system", content: systemPrompt },
    ...input.history.map((m): OpenAI.Chat.Completions.ChatCompletionMessageParam => {
      const role: "user" | "assistant" = m.role === "user" ? "user" : "assistant";
      return { role, content: m.content };
    }),
  ];

  const MAX_TURNS = 5;
  let turns = 0;

  while (turns < MAX_TURNS) {
    turns++;

    const completion = await client.chat.completions.create({
      model: MODEL,
      messages: messagesForLLM,
      tools: toolDefinitions,
      tool_choice: "auto",
      temperature: 0.4,
    });

    const choice = completion.choices[0];
    const msg = choice.message;

    // Si NO hay tool calls, devolvemos la respuesta tal cual
    if (!msg.tool_calls || msg.tool_calls.length === 0) {
      return msg.content ?? "";
    }

    // Si hay tool calls, ejecutarlas y meter los resultados en la conversación
    messagesForLLM.push({
      role: "assistant",
      content: msg.content ?? "",
      tool_calls: msg.tool_calls,
    });

    for (const call of msg.tool_calls) {
      if (call.type !== "function") continue;
      const name = call.function.name;
      let parsed: Record<string, unknown> = {};
      try {
        parsed = JSON.parse(call.function.arguments);
      } catch {
        parsed = {};
      }

      const result = await executeTool(name, parsed, {
        conversationId: input.conversationId,
      });

      messagesForLLM.push({
        role: "tool",
        tool_call_id: call.id,
        content: JSON.stringify(result),
      });
    }
  }

  // Si llegamos al límite de turnos sin respuesta, devolvemos algo neutro
  return "Déjame un momento — vuelvo contigo enseguida.";
}

/**
 * Validador para /setup: hace una llamada mínima para comprobar que la API key funciona.
 * Devuelve true si la key es válida, false si no.
 */
export async function validateApiKey(): Promise<{ ok: boolean; error?: string }> {
  try {
    const client = getClient();
    await client.models.list();
    return { ok: true };
  } catch (err) {
    return {
      ok: false,
      error: err instanceof Error ? err.message : String(err),
    };
  }
}
```

### 2.4 Tools del agente (las 4 funciones que ejecuta el modelo + núcleo de precios)

**Ruta: `src/lib/tools/pedido-core.ts`**

```typescript
import { getProductoByNombre, type PedidoItem } from "../db";

// Lógica compartida por cotizarPedido y guardarPedido: validar los productos
// contra el menú y calcular precios/subtotales/total EN EL SERVIDOR (nunca
// confiar en la aritmética del modelo).

export interface CalculoPedido {
  items: PedidoItem[];
  total: number;
  noEncontrados: string[];
  noDisponibles: string[];
}

export function calcularPedido(
  raw: Array<{ producto: string; cantidad: number }>
): CalculoPedido {
  const items: PedidoItem[] = [];
  const noEncontrados: string[] = [];
  const noDisponibles: string[] = [];
  let total = 0;

  for (const r of raw) {
    const cantidad = Math.max(1, Math.floor(Number(r.cantidad) || 0));
    const producto = getProductoByNombre(r.producto);

    if (!producto) {
      noEncontrados.push(r.producto);
      continue;
    }
    if (producto.disponible !== 1) {
      noDisponibles.push(producto.nombre);
      continue;
    }

    total += producto.precio * cantidad;
    items.push({ producto: producto.nombre, cantidad, precio: producto.precio });
  }

  total = Math.round(total * 100) / 100;
  return { items, total, noEncontrados, noDisponibles };
}

/** Subtotal (precio × cantidad) redondeado a 2 decimales. */
export function subtotal(item: PedidoItem): number {
  return Math.round(item.precio * item.cantidad * 100) / 100;
}

/**
 * Resumen legible para que el cliente confirme, con precio unitario, subtotal
 * por línea y total. Ej:
 *   3× Cappuccino — $3.50 c/u = $10.50
 *   1× Brownie amazónico — $3.80 c/u = $3.80
 *   Total: $14.30
 */
export function formatearResumen(items: PedidoItem[], total: number): string {
  const lineas = items.map(
    (i) => `${i.cantidad}× ${i.producto} — $${i.precio.toFixed(2)} c/u = $${subtotal(i).toFixed(2)}`
  );
  return `${lineas.join("\n")}\nTotal: $${total.toFixed(2)}`;
}
```

**Ruta: `src/lib/tools/consultar-menu.ts`**

```typescript
import type { ToolDefinition, ToolHandler } from "./index";
import { listProductosDisponibles } from "../db";

interface ConsultarMenuArgs {
  categoria?: string;
}

export const consultarMenuDefinition: ToolDefinition = {
  type: "function",
  function: {
    name: "consultarMenu",
    description:
      "Consulta el menú disponible del local. Úsala cuando el cliente pregunte qué hay, pida la carta, o para confirmar nombre y precio de un producto antes de tomar el pedido. Solo devuelve productos disponibles hoy.",
    parameters: {
      type: "object",
      properties: {
        categoria: {
          type: "string",
          description:
            "Categoría a filtrar (ej. 'cafés', 'bocadillos', 'bebidas'). Opcional: sin ella devuelve todo el menú.",
        },
      },
    },
  },
};

export const consultarMenuHandler: ToolHandler<ConsultarMenuArgs> = async (args) => {
  let productos = listProductosDisponibles(args.categoria);
  let nota: string | undefined;

  // Si se filtró por categoría y no hubo resultados, NO afirmamos que no hay:
  // devolvemos el menú completo para que el bot busque ahí y ofrezca lo real.
  if (productos.length === 0 && args.categoria && args.categoria.trim() !== "") {
    productos = listProductosDisponibles();
    nota = `No encontré una categoría llamada "${args.categoria}". Aquí tienes el menú completo: búscalo aquí antes de decirle al cliente que no hay algo.`;
  }

  if (productos.length === 0) {
    return { ok: true, productos: [], message: "El menú está vacío ahora mismo." };
  }

  return {
    ok: true,
    ...(nota ? { nota } : {}),
    productos: productos.map((p) => ({
      nombre: p.nombre,
      precio: p.precio,
      descripcion: p.descripcion ?? "",
      categoria: p.categoria ?? "",
    })),
  };
};
```

**Ruta: `src/lib/tools/cotizar-pedido.ts`**

```typescript
import type { ToolDefinition, ToolHandler } from "./index";
import { calcularPedido, formatearResumen, subtotal } from "./pedido-core";

interface CotizarPedidoArgs {
  items: Array<{ producto: string; cantidad: number }>;
}

export const cotizarPedidoDefinition: ToolDefinition = {
  type: "function",
  function: {
    name: "cotizarPedido",
    description:
      "Calcula el desglose del pedido con los precios REALES del menú: precio unitario, subtotal por producto y total. NO guarda nada. Úsala ANTES de pedir la confirmación al cliente, para mostrarle exactamente qué va a pagar. No calcules los precios tú: usa el campo 'resumen' que devuelve esta tool.",
    parameters: {
      type: "object",
      properties: {
        items: {
          type: "array",
          description: "Lista de productos con sus cantidades.",
          items: {
            type: "object",
            properties: {
              producto: {
                type: "string",
                description: "Nombre del producto tal como aparece en el menú.",
              },
              cantidad: {
                type: "number",
                description: "Cantidad de unidades de este producto.",
              },
            },
            required: ["producto", "cantidad"],
          },
        },
      },
      required: ["items"],
    },
  },
};

export const cotizarPedidoHandler: ToolHandler<CotizarPedidoArgs> = async (args) => {
  if (!Array.isArray(args.items) || args.items.length === 0) {
    return { ok: false, message: "No hay productos que cotizar." };
  }

  const { items, total, noEncontrados, noDisponibles } = calcularPedido(args.items);

  if (noEncontrados.length > 0) {
    return {
      ok: false,
      message: `Estos productos no están en el menú: ${noEncontrados.join(", ")}. Consulta el menú con consultarMenu y confirma con el cliente.`,
    };
  }

  if (noDisponibles.length > 0) {
    return {
      ok: false,
      message: `Ahora mismo no hay: ${noDisponibles.join(", ")}. Ofrécele una alternativa al cliente.`,
    };
  }

  return {
    ok: true,
    items: items.map((i) => ({
      producto: i.producto,
      cantidad: i.cantidad,
      precio: i.precio,
      subtotal: subtotal(i),
    })),
    total,
    resumen: formatearResumen(items, total),
    message:
      "Muéstrale al cliente el desglose del campo 'resumen' (tal cual, con los subtotales y el total), pregúntale si confirma y cómo va a pagar.",
  };
};
```

**Ruta: `src/lib/tools/guardar-pedido.ts`**

```typescript
import type { ToolDefinition, ToolHandler } from "./index";
import {
  getConversationById,
  insertPedido,
  type PedidoTipo,
  type PedidoMetodoPago,
} from "../db";
import { calcularPedido, formatearResumen } from "./pedido-core";
import { enviarPedidoAAirtable } from "../airtable";
import { enviarPedidoAWebhook } from "../pedido-webhook";

interface GuardarPedidoArgs {
  conversationId: number;
  items: Array<{ producto: string; cantidad: number }>;
  tipo: PedidoTipo;
  direccion?: string;
  metodoPago: PedidoMetodoPago;
}

const METODOS_PAGO_VALIDOS: readonly PedidoMetodoPago[] = ["efectivo", "tarjeta", "mercadopago"];

export const guardarPedidoDefinition: ToolDefinition = {
  type: "function",
  function: {
    name: "guardarPedido",
    description:
      "Registra el pedido del cliente. Úsala SOLO después de que el cliente haya confirmado los productos, las cantidades, si es para recoger o a domicilio, y el método de pago (efectivo, tarjeta o Mercado Pago). NO calcules el total tú: esta tool lo calcula con los precios reales del menú.",
    parameters: {
      type: "object",
      properties: {
        items: {
          type: "array",
          description: "Lista de productos pedidos con sus cantidades.",
          items: {
            type: "object",
            properties: {
              producto: {
                type: "string",
                description: "Nombre del producto tal como aparece en el menú.",
              },
              cantidad: {
                type: "number",
                description: "Cantidad de unidades de este producto.",
              },
            },
            required: ["producto", "cantidad"],
          },
        },
        tipo: {
          type: "string",
          enum: ["recoger", "domicilio"],
          description: "Si el pedido es para recoger en el local o para entrega a domicilio.",
        },
        direccion: {
          type: "string",
          description: "Dirección de entrega. Obligatoria si tipo es 'domicilio'.",
        },
        metodoPago: {
          type: "string",
          enum: ["efectivo", "tarjeta", "mercadopago"],
          description:
            "Cómo va a pagar el cliente: 'efectivo', 'tarjeta' o 'mercadopago' (Mercado Pago / transferencia). Pregúntaselo siempre antes de registrar el pedido.",
        },
      },
      required: ["items", "tipo", "metodoPago"],
    },
  },
};

export const guardarPedidoHandler: ToolHandler<GuardarPedidoArgs> = async (args) => {
  if (!args.conversationId) {
    return { ok: false, message: "No se pudo registrar el pedido: falta conversationId." };
  }

  const conv = getConversationById(args.conversationId);
  if (!conv) {
    return { ok: false, message: "No se pudo registrar el pedido: conversación no encontrada." };
  }

  if (!Array.isArray(args.items) || args.items.length === 0) {
    return { ok: false, message: "El pedido no tiene productos." };
  }

  if (args.tipo === "domicilio" && (!args.direccion || args.direccion.trim() === "")) {
    return {
      ok: false,
      message: "Falta la dirección de entrega para un pedido a domicilio. Pídesela al cliente.",
    };
  }

  if (!args.metodoPago || !METODOS_PAGO_VALIDOS.includes(args.metodoPago)) {
    return {
      ok: false,
      message:
        "Falta el método de pago. Pregúntale al cliente si paga con efectivo, tarjeta o Mercado Pago, y vuelve a registrar el pedido.",
    };
  }

  // Validar contra el menú y calcular el total en el servidor (nunca confiar en el LLM).
  const { items, total, noEncontrados, noDisponibles } = calcularPedido(args.items);

  if (noEncontrados.length > 0) {
    return {
      ok: false,
      message: `Estos productos no están en el menú: ${noEncontrados.join(", ")}. Consulta el menú y confirma con el cliente.`,
    };
  }

  if (noDisponibles.length > 0) {
    return {
      ok: false,
      message: `Ahora mismo no hay: ${noDisponibles.join(", ")}. Ofrécele una alternativa al cliente.`,
    };
  }

  const pedidoId = insertPedido({
    conversationId: args.conversationId,
    phone: conv.phone,
    items,
    total,
    tipo: args.tipo,
    direccion: args.direccion ?? null,
    metodoPago: args.metodoPago,
  });

  // Espejo del pedido en herramientas externas (tabla visual para el equipo).
  // Opcional y no bloqueante: si no están configuradas o fallan, el pedido ya
  // quedó guardado en la BD local y el flujo continúa sin error.
  const pedidoExterno = {
    pedidoId,
    cliente: conv.name,
    phone: conv.phone,
    items,
    total,
    tipo: args.tipo,
    direccion: args.direccion ?? null,
    metodoPago: args.metodoPago,
  };
  await Promise.allSettled([
    enviarPedidoAAirtable(pedidoExterno), // AIRTABLE_* → tabla Airtable
    enviarPedidoAWebhook(pedidoExterno), // PEDIDOS_WEBHOOK_URL → Google Sheets / Make / etc.
  ]);

  return {
    ok: true,
    pedidoId,
    total,
    items,
    tipo: args.tipo,
    resumen: formatearResumen(items, total),
    message: `Pedido registrado. Confírmaselo al cliente mostrándole el desglose del campo 'resumen' (con subtotales y total) e indícale el tiempo estimado y cómo va a pagar.`,
  };
};
```

**Ruta: `src/lib/tools/derivar-humano.ts`**

```typescript
import type { ToolDefinition, ToolHandler } from "./index";
import { setMode } from "../db";

interface DerivarHumanoArgs {
  conversationId: number;
  razon: string;
}

export const derivarHumanoDefinition: ToolDefinition = {
  type: "function",
  function: {
    name: "derivarHumano",
    description:
      "Cambia la conversación a modo HUMAN. Úsala cuando el lead pida algo que no puedes resolver: precios específicos, casos raros, quejas, peticiones fuera del scope. La conversación queda silenciada para el bot y aparece destacada en el dashboard para que un humano responda.",
    parameters: {
      type: "object",
      properties: {
        razon: {
          type: "string",
          description: "Por qué se deriva. Útil para el humano que va a tomar la conversación.",
        },
      },
      required: ["razon"],
    },
  },
};

export const derivarHumanoHandler: ToolHandler<DerivarHumanoArgs> = async (args) => {
  if (!args.conversationId) {
    return {
      ok: false,
      message: "No se pudo derivar: falta conversationId (bug del wrapper de tools)",
    };
  }

  setMode(args.conversationId, "HUMAN");

  return {
    ok: true,
    message: `Conversación derivada a HUMAN. Razón: ${args.razon}`,
    instruccion:
      "Responde al usuario con algo como: 'Voy a derivarte con un compañero. Te responderá lo antes posible.' No respondas más en esta conversación.",
  };
};
```

**Ruta: `src/lib/tools/index.ts`**

```typescript
import {
  consultarMenuDefinition,
  consultarMenuHandler,
} from "./consultar-menu";
import {
  cotizarPedidoDefinition,
  cotizarPedidoHandler,
} from "./cotizar-pedido";
import {
  guardarPedidoDefinition,
  guardarPedidoHandler,
} from "./guardar-pedido";
import {
  derivarHumanoDefinition,
  derivarHumanoHandler,
} from "./derivar-humano";

// ============================================================
// Tipos compartidos
// ============================================================

export interface ToolDefinition {
  type: "function";
  function: {
    name: string;
    description: string;
    parameters: {
      type: "object";
      properties: Record<string, unknown>;
      required?: string[];
    };
  };
}

// El handler de cada tool define sus propios argumentos.
// Aquí trabajamos con un wrapper que acepta unknown args (los validamos al entrar).
export type ToolHandler<TArgs = Record<string, unknown>> = (
  args: TArgs & { conversationId?: number }
) => Promise<Record<string, unknown>>;

// ============================================================
// Registry — usamos wrappers que aceptan unknown y delegan a los handlers tipados
// ============================================================

export const toolDefinitions: ToolDefinition[] = [
  consultarMenuDefinition,
  cotizarPedidoDefinition,
  guardarPedidoDefinition,
  derivarHumanoDefinition,
];

type GenericHandler = (
  args: Record<string, unknown> & { conversationId?: number }
) => Promise<Record<string, unknown>>;

const handlers: Record<string, GenericHandler> = {
  consultarMenu: (args) =>
    consultarMenuHandler(args as unknown as Parameters<typeof consultarMenuHandler>[0]),
  cotizarPedido: (args) =>
    cotizarPedidoHandler(args as unknown as Parameters<typeof cotizarPedidoHandler>[0]),
  guardarPedido: (args) =>
    guardarPedidoHandler(args as unknown as Parameters<typeof guardarPedidoHandler>[0]),
  derivarHumano: (args) =>
    derivarHumanoHandler(
      args as unknown as Parameters<typeof derivarHumanoHandler>[0]
    ),
};

export async function executeTool(
  toolName: string,
  args: Record<string, unknown>,
  context: { conversationId: number }
): Promise<Record<string, unknown>> {
  const handler = handlers[toolName];
  if (!handler) {
    return { ok: false, message: `Tool desconocida: ${toolName}` };
  }
  return handler({ ...args, conversationId: context.conversationId });
}
```

### 2.5 Espejos de pedidos (opcionales: Airtable + webhook/Google Sheets)

**Ruta: `src/lib/airtable.ts`**

```typescript
import pino from "pino";
import type { PedidoItem, PedidoTipo, PedidoMetodoPago } from "./db";

const logger = pino({ level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info" });

// Integración opcional con Airtable. Si no hay AIRTABLE_API_KEY en .env.local,
// esta integración se desactiva sola y el bot sigue funcionando igual (el pedido
// ya quedó guardado en la base de datos local antes de llamar aquí).
//
// El envío es "fire-and-forget": nunca lanza. Si Airtable falla (red, token
// caducado, etc.) se registra un warning y el flujo del pedido continúa normal.

interface PedidoAirtable {
  pedidoId: number;
  cliente: string | null;
  phone: string;
  items: PedidoItem[];
  total: number;
  tipo: PedidoTipo;
  direccion: string | null;
  metodoPago: PedidoMetodoPago;
}

const ETIQUETA_METODO_PAGO: Record<PedidoMetodoPago, string> = {
  efectivo: "💵 Efectivo",
  tarjeta: "💳 Tarjeta",
  mercadopago: "📱 Mercado Pago",
};

export function airtableConfigurado(): boolean {
  return Boolean(
    process.env.AIRTABLE_API_KEY &&
      process.env.AIRTABLE_BASE_ID &&
      process.env.AIRTABLE_TABLE_ID
  );
}

function formatearProductos(items: PedidoItem[]): string {
  // Un producto por línea, legible para el mostrador:
  // "2× Café do Pits — $4.20"
  return items
    .map((i) => `${i.cantidad}× ${i.producto} — $${i.precio.toFixed(2)}`)
    .join("\n");
}

function formatearTelefono(phone: string): string {
  const limpio = phone.replace(/[^\d]/g, "");
  return limpio.startsWith("+") ? limpio : `+${limpio}`;
}

export async function enviarPedidoAAirtable(pedido: PedidoAirtable): Promise<void> {
  if (!airtableConfigurado()) return;

  const baseId = process.env.AIRTABLE_BASE_ID!;
  const tableId = process.env.AIRTABLE_TABLE_ID!;
  const apiKey = process.env.AIRTABLE_API_KEY!;

  const fields: Record<string, unknown> = {
    Pedido: `#${pedido.pedidoId}`,
    Estado: "🔴 Nuevo",
    Cliente: pedido.cliente && pedido.cliente.trim() !== "" ? pedido.cliente : "Sin nombre",
    Teléfono: formatearTelefono(pedido.phone),
    Tipo: pedido.tipo === "domicilio" ? "🛵 Domicilio" : "🏠 Recoger",
    "Método de pago": ETIQUETA_METODO_PAGO[pedido.metodoPago] ?? pedido.metodoPago,
    Productos: formatearProductos(pedido.items),
    Total: pedido.total,
    "Hora del pedido": new Date().toISOString(),
  };

  if (pedido.direccion && pedido.direccion.trim() !== "") {
    fields["Dirección"] = pedido.direccion;
  }

  const url = `https://api.airtable.com/v0/${baseId}/${encodeURIComponent(tableId)}`;
  const post = (f: Record<string, unknown>) =>
    fetch(url, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ records: [{ fields: f }], typecast: true }),
    });

  try {
    let res = await post(fields);

    // Si la columna "Método de pago" todavía no existe en la base, Airtable
    // rechaza TODO el registro (422 UNKNOWN_FIELD_NAME). Para no perder el espejo
    // del pedido, reintentamos sin ese campo y avisamos de que hay que crearla.
    if (res.status === 422) {
      const body = await res.text();
      if (body.includes("Método de pago") || body.includes("UNKNOWN_FIELD_NAME")) {
        logger.warn(
          `[airtable] la columna "Método de pago" no existe aún en tu base. Créala (tipo Single select) para registrar el pago. Reintento sin ese campo…`
        );
        const sinMetodo = { ...fields };
        delete sinMetodo["Método de pago"];
        res = await post(sinMetodo);
      } else {
        logger.warn(
          `[airtable] pedido #${pedido.pedidoId} NO se envió (HTTP 422): ${body.slice(0, 300)}`
        );
        return;
      }
    }

    if (!res.ok) {
      const body = await res.text();
      logger.warn(
        `[airtable] pedido #${pedido.pedidoId} NO se envió (HTTP ${res.status}): ${body.slice(0, 300)}`
      );
      return;
    }

    logger.info(`[airtable] ✓ pedido #${pedido.pedidoId} registrado en Airtable`);
  } catch (err) {
    logger.warn(
      `[airtable] error de red enviando pedido #${pedido.pedidoId}: ${
        err instanceof Error ? err.message : String(err)
      }`
    );
  }
}

// ------------------------------------------------------------------
// Lectura: estados de los pedidos en Airtable (para la pestaña de stats)
//
// Airtable es donde el equipo mueve cada pedido por sus estados
// (Nuevo → En preparación → Entregado…). El dashboard lee esa columna
// para el desglose por estado. Devuelve un mapa idPedido → Estado.
//
// Requiere que el token tenga el permiso data.records:read (además del
// data.records:write que ya usa la escritura). Si no está configurado o
// falla, devuelve un mapa vacío y el dashboard degrada sin romperse.
// ------------------------------------------------------------------

interface AirtableRecord {
  id: string;
  fields: Record<string, unknown>;
}

export interface AirtablePedidoInfo {
  estado?: string;
  metodoPago?: string;
}

const TTL_CACHE_MS = 15_000;
let _cacheInfo: { at: number; data: Map<number, AirtablePedidoInfo> } | null = null;

/** Extrae el id numérico del campo "Pedido" de Airtable ("#42" → 42). */
function parsearIdPedido(valor: unknown): number | null {
  if (typeof valor !== "string") return null;
  const m = valor.match(/\d+/);
  return m ? Number(m[0]) : null;
}

/**
 * Devuelve un mapa `idPedido → { estado, metodoPago }` leyendo la tabla de
 * Airtable (donde el equipo gestiona ambos campos a mano). Cacheado ~15s para
 * no golpear el límite de la API (5 req/s). Si Airtable no está configurado o
 * falla, devuelve el último mapa válido cacheado (o vacío) para no romper el
 * dashboard.
 */
export async function listarInfoDeAirtable(): Promise<Map<number, AirtablePedidoInfo>> {
  if (!airtableConfigurado()) return new Map();

  if (_cacheInfo && Date.now() - _cacheInfo.at < TTL_CACHE_MS) {
    return _cacheInfo.data;
  }

  const baseId = process.env.AIRTABLE_BASE_ID!;
  const tableId = process.env.AIRTABLE_TABLE_ID!;
  const apiKey = process.env.AIRTABLE_API_KEY!;

  const mapa = new Map<number, AirtablePedidoInfo>();

  try {
    let offset: string | undefined;
    do {
      const params = new URLSearchParams();
      params.append("fields[]", "Pedido");
      params.append("fields[]", "Estado");
      params.append("fields[]", "Método de pago");
      params.set("pageSize", "100");
      if (offset) params.set("offset", offset);

      const res = await fetch(
        `https://api.airtable.com/v0/${baseId}/${encodeURIComponent(tableId)}?${params.toString()}`,
        { headers: { Authorization: `Bearer ${apiKey}` } }
      );

      if (!res.ok) {
        const body = await res.text();
        logger.warn(
          `[airtable] no se pudieron leer los pedidos (HTTP ${res.status}): ${body.slice(0, 200)}`
        );
        return _cacheInfo?.data ?? new Map();
      }

      const data = (await res.json()) as { records: AirtableRecord[]; offset?: string };
      for (const rec of data.records) {
        const id = parsearIdPedido(rec.fields["Pedido"]);
        if (id === null) continue;
        const estado = rec.fields["Estado"];
        const metodoPago = rec.fields["Método de pago"];
        const info: AirtablePedidoInfo = {};
        if (typeof estado === "string" && estado.trim() !== "") info.estado = estado.trim();
        if (typeof metodoPago === "string" && metodoPago.trim() !== "") info.metodoPago = metodoPago.trim();
        mapa.set(id, info);
      }
      offset = data.offset;
    } while (offset);

    _cacheInfo = { at: Date.now(), data: mapa };
    return mapa;
  } catch (err) {
    logger.warn(
      `[airtable] error de red leyendo pedidos: ${err instanceof Error ? err.message : String(err)}`
    );
    return _cacheInfo?.data ?? new Map();
  }
}
```

**Ruta: `src/lib/pedido-webhook.ts`**

```typescript
import pino from "pino";
import type { PedidoItem, PedidoTipo } from "./db";

const logger = pino({ level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info" });

// Salida genérica de pedidos por webhook HTTP POST. Opcional y no bloqueante.
// Sirve para Google Sheets (vía un Google Apps Script publicado como Web App),
// Make, Zapier, n8n o cualquier endpoint que acepte un JSON.
//
// Se activa si existe PEDIDOS_WEBHOOK_URL en .env.local. Si no, no hace nada.
// Nunca lanza: si el webhook falla, el pedido ya quedó guardado en la BD local.

interface PedidoWebhook {
  pedidoId: number;
  cliente: string | null;
  phone: string;
  items: PedidoItem[];
  total: number;
  tipo: PedidoTipo;
  direccion: string | null;
}

export function webhookConfigurado(): boolean {
  return Boolean(process.env.PEDIDOS_WEBHOOK_URL);
}

export async function enviarPedidoAWebhook(pedido: PedidoWebhook): Promise<void> {
  const url = process.env.PEDIDOS_WEBHOOK_URL;
  if (!url) return;

  // JSON plano y legible: cada campo listo para volcar en una fila de hoja.
  const payload = {
    pedido: `#${pedido.pedidoId}`,
    estado: "Nuevo",
    cliente:
      pedido.cliente && pedido.cliente.trim() !== "" ? pedido.cliente : "Sin nombre",
    telefono: pedido.phone,
    tipo: pedido.tipo,
    productos: pedido.items
      .map((i) => `${i.cantidad}x ${i.producto} ($${i.precio.toFixed(2)})`)
      .join(", "),
    total: pedido.total,
    direccion: pedido.direccion ?? "",
    hora: new Date().toISOString(),
  };

  try {
    const res = await fetch(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(payload),
    });

    if (!res.ok) {
      const body = await res.text();
      logger.warn(
        `[webhook] pedido #${pedido.pedidoId} NO se envió (HTTP ${res.status}): ${body.slice(0, 200)}`
      );
      return;
    }

    logger.info(`[webhook] ✓ pedido #${pedido.pedidoId} enviado al webhook`);
  } catch (err) {
    logger.warn(
      `[webhook] error de red enviando pedido #${pedido.pedidoId}: ${
        err instanceof Error ? err.message : String(err)
      }`
    );
  }
}
```

---

## FASE 3 — Scripts (VERBATIM)

**Importante:** `scripts/env-loader.ts` es un módulo de solo-efecto que carga `.env.local` en `process.env`. Debe ser el **PRIMER import** de `scripts/start-bot.ts` (y de cualquier script que use las variables), o `OPENROUTER_API_KEY` saldrá `undefined` por el hoisting de los módulos ES.

**Ruta: `scripts/env-loader.ts`**

```typescript
// Carga .env.local en process.env ANTES de cualquier otro import.
// Side effect puro, sin exports — debe importarse como primer módulo en start-bot.ts.
// Resuelve el bug clásico de hoisting de ES modules en Node + tsx.

import path from "node:path";
import fs from "node:fs";

const envPath = path.resolve(process.cwd(), ".env.local");

if (fs.existsSync(envPath)) {
  const text = fs.readFileSync(envPath, "utf-8");
  for (const rawLine of text.split(/\r?\n/)) {
    const line = rawLine.trim();
    if (!line || line.startsWith("#")) continue;
    const eq = line.indexOf("=");
    if (eq < 0) continue;
    const key = line.slice(0, eq).trim();
    let value = line.slice(eq + 1).trim();
    if (
      (value.startsWith('"') && value.endsWith('"')) ||
      (value.startsWith("'") && value.endsWith("'"))
    ) {
      value = value.slice(1, -1);
    }
    if (!(key in process.env)) {
      process.env[key] = value;
    }
  }
}
```

**Ruta: `scripts/start-bot.ts`**

```typescript
// IMPORTANTE: env-loader debe ser el PRIMER import.
// Los ES module imports se hoistean al inicio del archivo, así que cualquier
// import que lea process.env en su top-level necesita que el .env.local
// se haya cargado YA. env-loader.ts es side-effect only y puebla process.env
// antes de que se evalúen el resto de imports.
import "./env-loader";

import pino from "pino";
import { start, watchRestartFlag } from "../src/lib/baileys/client";

const logger = pino({
  level: (process.env.LOG_LEVEL as pino.Level | undefined) ?? "info",
});

async function main(): Promise<void> {
  logger.info("[bot] arrancando agente WhatsApp...");

  if (!process.env.OPENROUTER_API_KEY || process.env.OPENROUTER_API_KEY === "") {
    logger.error(
      "[bot] OPENROUTER_API_KEY no está configurada. Edita .env.local o ejecuta /setup en Claude Code."
    );
    process.exit(1);
  }

  try {
    await start();
    watchRestartFlag();
    logger.info("[bot] esperando QR scan en el dashboard (localhost:3000)...");
  } catch (err) {
    logger.error({ err }, "[bot] error fatal al arrancar");
    process.exit(1);
  }
}

main().catch((err) => {
  logger.error({ err }, "[bot] error no capturado");
  process.exit(1);
});

// Graceful shutdown
process.on("SIGINT", () => {
  logger.info("[bot] SIGINT recibido, cerrando...");
  process.exit(0);
});

process.on("SIGTERM", () => {
  logger.info("[bot] SIGTERM recibido, cerrando...");
  process.exit(0);
});
```

**Ruta: `scripts/ensure-build.ts`**

```typescript
/**
 * ensure-build.ts
 *
 * Garantiza que el build de producción de Next (.next) esté al día ANTES de
 * arrancar la web con `next start`. Si el código fuente es más nuevo que el
 * build (o el build no existe), recompila. Si el build ya está fresco, no hace
 * nada.
 *
 * Por qué existe: `npm run start` sirve el build compilado, no el código fuente.
 * Si alguien cambia algo en src/ y arranca sin recompilar, la web sirve la
 * versión vieja (p.ej. una ruta de API nueva devuelve 404 y una pestaña del
 * dashboard aparece rota o vacía). Este script evita ese desfase de raíz.
 *
 * En el servidor de despliegue (nixpacks) el build se hace en la fase `build`,
 * así que al llegar aquí el .next ya está fresco y este script no recompila:
 * cero doble compilación.
 *
 * Cross-platform: solo Node + path, sin comandos shell-only.
 */
import { spawnSync } from "node:child_process";
import fs from "node:fs";
import path from "node:path";

const ROOT = path.join(__dirname, "..");
const BUILD_ID = path.join(ROOT, ".next", "BUILD_ID");

// Rutas cuyo cambio invalida el build.
const WATCH_DIRS = [path.join(ROOT, "src"), path.join(ROOT, "public")];
const WATCH_FILES = [
  path.join(ROOT, "package.json"),
  path.join(ROOT, "next.config.ts"),
  path.join(ROOT, "postcss.config.mjs"),
  path.join(ROOT, "tsconfig.json"),
];

/** Devuelve el mtime (ms) más reciente encontrado dentro de un directorio. */
function newestMtimeEnDir(dir: string): number {
  let newest = 0;
  let entries: fs.Dirent[];
  try {
    entries = fs.readdirSync(dir, { withFileTypes: true });
  } catch {
    return 0; // el directorio no existe (p.ej. public/ opcional)
  }
  for (const entry of entries) {
    const full = path.join(dir, entry.name);
    if (entry.isDirectory()) {
      newest = Math.max(newest, newestMtimeEnDir(full));
    } else {
      try {
        newest = Math.max(newest, fs.statSync(full).mtimeMs);
      } catch {
        // archivo borrado en carrera; ignorar
      }
    }
  }
  return newest;
}

function mtimeDe(file: string): number {
  try {
    return fs.statSync(file).mtimeMs;
  } catch {
    return 0;
  }
}

function buildEstaFresco(): boolean {
  const buildMtime = mtimeDe(BUILD_ID);
  if (buildMtime === 0) return false; // no hay build

  let fuenteMasReciente = 0;
  for (const dir of WATCH_DIRS) {
    fuenteMasReciente = Math.max(fuenteMasReciente, newestMtimeEnDir(dir));
  }
  for (const file of WATCH_FILES) {
    fuenteMasReciente = Math.max(fuenteMasReciente, mtimeDe(file));
  }

  return buildMtime >= fuenteMasReciente;
}

if (buildEstaFresco()) {
  console.log("[ensure-build] build al día, no recompilo.");
  process.exit(0);
}

console.log("[ensure-build] código más nuevo que el build → recompilando (npm run build)...");
const res = spawnSync("npm", ["run", "build"], {
  cwd: ROOT,
  stdio: "inherit",
  shell: process.platform === "win32", // en Windows npm es npm.cmd
});

process.exit(res.status ?? 1);
```

**Ruta: `scripts/cargar-menu.ts`**

```typescript
// Carga el menú real del local desde prompts/menu.json a la base de datos.
// Reemplaza el menú completo (borra el anterior e inserta el nuevo).
// Ejecutar con: npm run menu:cargar
// Cross-platform. Lo usa /personaliza tras generar prompts/menu.json.

import path from "node:path";
import fs from "node:fs";
import { replaceProductos, type MenuItemInput } from "../src/lib/db";

const MENU_PATH = path.resolve(process.cwd(), "prompts", "menu.json");

if (!fs.existsSync(MENU_PATH)) {
  console.error(
    "No existe prompts/menu.json. Ejecuta /personaliza en Claude Code para crearlo,\n" +
      "o copia prompts/menu.example.json a prompts/menu.json y edítalo."
  );
  process.exit(1);
}

let data: { productos?: unknown };
try {
  data = JSON.parse(fs.readFileSync(MENU_PATH, "utf-8"));
} catch (err) {
  console.error(
    `prompts/menu.json no es un JSON válido: ${err instanceof Error ? err.message : String(err)}`
  );
  process.exit(1);
}

if (!Array.isArray(data.productos) || data.productos.length === 0) {
  console.error("prompts/menu.json no tiene un array 'productos' con al menos un producto.");
  process.exit(1);
}

const items: MenuItemInput[] = [];
for (const [i, raw] of (data.productos as unknown[]).entries()) {
  const p = raw as Record<string, unknown>;
  const nombre = typeof p.nombre === "string" ? p.nombre.trim() : "";
  const precio = Number(p.precio);

  if (!nombre) {
    console.error(`Producto #${i + 1}: falta 'nombre'.`);
    process.exit(1);
  }
  if (!Number.isFinite(precio) || precio < 0) {
    console.error(`Producto "${nombre}": 'precio' inválido (${String(p.precio)}).`);
    process.exit(1);
  }

  items.push({
    nombre,
    precio,
    descripcion: typeof p.descripcion === "string" ? p.descripcion : undefined,
    categoria: typeof p.categoria === "string" ? p.categoria : undefined,
    disponible: p.disponible === undefined ? true : Boolean(p.disponible),
  });
}

const n = replaceProductos(items);
console.log(`Menú cargado: ${n} producto(s). El menú anterior fue reemplazado.`);
process.exit(0);
```

**Ruta: `scripts/seed-menu.ts`**

```typescript
// Carga un menú de ejemplo en la tabla `productos`.
// Ejecutar con: npm run seed:menu
// Cross-platform. Idempotente: no duplica productos que ya existan (por nombre).
//
// Edita el array MENU con la carta real de tu local.

import { insertProducto, getProductoByNombre } from "../src/lib/db";

interface MenuItem {
  nombre: string;
  precio: number;
  descripcion?: string;
  categoria?: string;
  disponible?: boolean;
}

const MENU: MenuItem[] = [
  // Cafés
  { nombre: "Café solo", precio: 1.3, categoria: "Cafés", descripcion: "Espresso corto" },
  { nombre: "Cortado", precio: 1.5, categoria: "Cafés", descripcion: "Espresso con un toque de leche" },
  { nombre: "Café con leche", precio: 1.8, categoria: "Cafés", descripcion: "Espresso con leche caliente" },
  { nombre: "Flat white", precio: 2.6, categoria: "Cafés", descripcion: "Doble espresso con leche texturizada" },
  { nombre: "Capuccino", precio: 2.4, categoria: "Cafés", descripcion: "Espresso, leche y espuma" },

  // Desayunos
  { nombre: "Tostada con tomate", precio: 2.5, categoria: "Desayunos", descripcion: "Pan de masa madre, tomate y AOVE" },
  { nombre: "Tostada de aguacate", precio: 5.5, categoria: "Desayunos", descripcion: "Aguacate, huevo poché y semillas" },
  { nombre: "Croissant", precio: 2.0, categoria: "Desayunos", descripcion: "De mantequilla, recién horneado" },

  // Bocadillos
  { nombre: "Bocadillo de jamón", precio: 4.5, categoria: "Bocadillos", descripcion: "Jamón serrano y tomate" },
  { nombre: "Bocadillo vegetal", precio: 4.8, categoria: "Bocadillos", descripcion: "Lechuga, tomate, huevo, atún y mayonesa" },

  // Bebidas frías
  { nombre: "Zumo de naranja", precio: 2.8, categoria: "Bebidas", descripcion: "Natural exprimido" },
  { nombre: "Agua mineral", precio: 1.2, categoria: "Bebidas" },
  { nombre: "Refresco", precio: 2.0, categoria: "Bebidas", descripcion: "Cola, limón o naranja" },
];

let insertados = 0;
let saltados = 0;

for (const item of MENU) {
  if (getProductoByNombre(item.nombre)) {
    saltados++;
    continue;
  }
  insertProducto(
    item.nombre,
    item.precio,
    item.descripcion,
    item.categoria,
    item.disponible ?? true
  );
  insertados++;
}

console.log(`Menú cargado. Insertados: ${insertados}. Ya existentes (saltados): ${saltados}.`);
process.exit(0);
```

**Ruta: `scripts/check-system.ts`**

```typescript
// Verifica que el sistema cumple los requisitos del kit.
// Ejecutar con: npm run check
// Cross-platform: funciona en Mac, Windows y Linux.

import os from "node:os";
import fs from "node:fs";
import path from "node:path";
import { execSync } from "node:child_process";

interface CheckResult {
  ok: boolean;
  label: string;
  detail: string;
  fix?: string;
}

const checks: CheckResult[] = [];

// 1. Node.js version
{
  const v = process.versions.node;
  const major = parseInt(v.split(".")[0], 10);
  checks.push({
    ok: major >= 20,
    label: `Node.js ${v}`,
    detail: major >= 20 ? "Versión OK (≥20)" : `Necesitas Node ≥20 (tienes ${v})`,
    fix: major >= 20 ? undefined : "Descarga el LTS más reciente: https://nodejs.org/es/download",
  });
}

// 2. Sistema operativo
{
  const platform = process.platform;
  const supported = ["darwin", "win32", "linux"];
  checks.push({
    ok: supported.includes(platform),
    label: `SO: ${platform} (${os.arch()})`,
    detail: supported.includes(platform) ? "Soportado" : "SO no probado",
  });
}

// 3. npm disponible
{
  try {
    const v = execSync("npm --version", { encoding: "utf-8" }).trim();
    checks.push({
      ok: true,
      label: `npm ${v}`,
      detail: "Disponible",
    });
  } catch {
    checks.push({
      ok: false,
      label: "npm",
      detail: "No encontrado",
      fix: "Reinstala Node.js (npm viene incluido): https://nodejs.org/es/download",
    });
  }
}

// 4. Espacio libre en el directorio actual
{
  try {
    const stat = fs.statfsSync(process.cwd());
    const freeMB = Math.floor((stat.bavail * stat.bsize) / (1024 * 1024));
    checks.push({
      ok: freeMB >= 500,
      label: `Espacio libre: ${freeMB} MB`,
      detail: freeMB >= 500 ? "Suficiente" : "Necesitas al menos 500 MB libres",
    });
  } catch {
    // statfsSync no está en Node 18; en Node 20+ sí. Si falla, no es bloqueante.
    checks.push({
      ok: true,
      label: "Espacio en disco",
      detail: "No se pudo medir (no es bloqueante)",
    });
  }
}

// 5. Archivos clave del kit
{
  const required = ["package.json", "src/lib/db.ts", "scripts/start-bot.ts"];
  const missing = required.filter((f) => !fs.existsSync(path.resolve(process.cwd(), f)));
  checks.push({
    ok: missing.length === 0,
    label: "Estructura del kit",
    detail: missing.length === 0 ? "Completa" : `Faltan: ${missing.join(", ")}`,
    fix: missing.length === 0 ? undefined : "Vuelve a descomprimir el ZIP del kit.",
  });
}

// 6. .env.local existe
{
  const envLocal = fs.existsSync(path.resolve(process.cwd(), ".env.local"));
  const envExample = fs.existsSync(path.resolve(process.cwd(), ".env.example"));
  checks.push({
    ok: envLocal,
    label: ".env.local",
    detail: envLocal
      ? "Configurado"
      : envExample
      ? "No configurado todavía"
      : "Falta también .env.example",
    fix: envLocal ? undefined : "Ejecuta /setup en Claude Code (lo crea automáticamente)",
  });
}

// 7. node_modules instalado
{
  const installed = fs.existsSync(path.resolve(process.cwd(), "node_modules"));
  checks.push({
    ok: installed,
    label: "Dependencias",
    detail: installed ? "Instaladas" : "Faltan",
    fix: installed ? undefined : "Ejecuta: npm install",
  });
}

// ============================================================
// Render del resultado
// ============================================================

const COLORS = {
  reset: "\x1b[0m",
  green: "\x1b[32m",
  red: "\x1b[31m",
  yellow: "\x1b[33m",
  dim: "\x1b[2m",
  bold: "\x1b[1m",
};

console.log("");
console.log(`${COLORS.bold}Comprobando sistema...${COLORS.reset}`);
console.log("");

let allOk = true;
for (const c of checks) {
  const icon = c.ok ? `${COLORS.green}✓${COLORS.reset}` : `${COLORS.red}✗${COLORS.reset}`;
  console.log(`  ${icon} ${COLORS.bold}${c.label}${COLORS.reset}`);
  console.log(`    ${COLORS.dim}${c.detail}${COLORS.reset}`);
  if (c.fix) {
    console.log(`    ${COLORS.yellow}→ ${c.fix}${COLORS.reset}`);
  }
  if (!c.ok) allOk = false;
}

console.log("");
if (allOk) {
  console.log(`${COLORS.green}${COLORS.bold}Todo OK.${COLORS.reset} Listo para continuar.`);
  process.exit(0);
} else {
  console.log(`${COLORS.red}${COLORS.bold}Hay problemas que resolver.${COLORS.reset}`);
  console.log(`${COLORS.dim}Sigue las flechas amarillas (→) para arreglarlos.${COLORS.reset}`);
  process.exit(1);
}
```

**Ruta: `scripts/doctor.ts`**

```typescript
// Diagnóstico de errores comunes del kit.
// Ejecutar con: npm run doctor
// Cross-platform.

import "./env-loader";
import fs from "node:fs";
import path from "node:path";
import { execSync } from "node:child_process";

const COLORS = {
  reset: "\x1b[0m",
  green: "\x1b[32m",
  red: "\x1b[31m",
  yellow: "\x1b[33m",
  blue: "\x1b[34m",
  dim: "\x1b[2m",
  bold: "\x1b[1m",
};

const issues: string[] = [];

function check(label: string, ok: boolean, fix?: string): void {
  const icon = ok ? `${COLORS.green}✓${COLORS.reset}` : `${COLORS.red}✗${COLORS.reset}`;
  console.log(`  ${icon} ${label}`);
  if (!ok && fix) {
    console.log(`    ${COLORS.yellow}→ ${fix}${COLORS.reset}`);
    issues.push(`${label}: ${fix}`);
  }
}

console.log("");
console.log(`${COLORS.bold}${COLORS.blue}Diagnóstico del kit${COLORS.reset}`);
console.log(`${COLORS.dim}Buscando los 10 errores conocidos del agente WhatsApp...${COLORS.reset}`);
console.log("");

// ============================================================
// 1. .env.local existe y tiene OPENROUTER_API_KEY
// ============================================================
console.log(`${COLORS.bold}1. Variables de entorno${COLORS.reset}`);
{
  const envLocal = path.resolve(process.cwd(), ".env.local");
  const exists = fs.existsSync(envLocal);
  check(".env.local existe", exists, "Ejecuta /setup en Claude Code o copia .env.example a .env.local");

  if (exists) {
    const hasKey = !!process.env.OPENROUTER_API_KEY && process.env.OPENROUTER_API_KEY !== "";
    check(
      "OPENROUTER_API_KEY configurada",
      hasKey,
      "Pega tu API key de OpenRouter en .env.local (la sacas de openrouter.ai/keys)"
    );

    const model = process.env.OPENROUTER_MODEL ?? "";
    const isFreeModel = model.endsWith(":free");
    check(
      `Modelo: ${model || "(por defecto)"}`,
      !isFreeModel,
      isFreeModel
        ? "Los modelos :free están saturados en producción. Cambia a openai/gpt-4o-mini en .env.local"
        : undefined
    );
  }
}

// ============================================================
// 2. node_modules instalado y TypeScript pasa
// ============================================================
console.log("");
console.log(`${COLORS.bold}2. Dependencias${COLORS.reset}`);
{
  const installed = fs.existsSync(path.resolve(process.cwd(), "node_modules"));
  check("node_modules instalado", installed, "Ejecuta: npm install");

  if (installed) {
    try {
      execSync("npx tsc --noEmit", { stdio: "pipe" });
      check("TypeScript pasa (npx tsc --noEmit)", true);
    } catch {
      check("TypeScript", false, "Hay errores de tipos. Ejecuta 'npx tsc --noEmit' para verlos");
    }
  }
}

// ============================================================
// 3. Estado de conexión WhatsApp
// ============================================================
console.log("");
console.log(`${COLORS.bold}3. Conexión WhatsApp${COLORS.reset}`);
{
  const dbPath = path.resolve(process.cwd(), "data", "messages.db");
  const dbExists = fs.existsSync(dbPath);
  check(
    "Base de datos existe (data/messages.db)",
    dbExists,
    "La base de datos se crea automáticamente la primera vez que arranques el bot (npm run start:bot)"
  );

  if (dbExists) {
    try {
      // No importamos db.ts aquí para no ejecutar todo el DDL en este script.
      // Usamos sqlite a través de better-sqlite3 directamente con read-only.
      const Database = require("better-sqlite3");
      const db = new Database(dbPath, { readonly: true });
      const row = db
        .prepare("SELECT status, phone, qr_string FROM connection_state WHERE id = 1")
        .get() as { status: string; phone: string | null; qr_string: string | null } | undefined;
      db.close();

      if (!row) {
        check("Estado de conexión", false, "Tabla connection_state vacía. Arranca el bot.");
      } else {
        const states = {
          connected: { ok: true, msg: `Conectado como ${row.phone ?? "?"}` },
          qr: { ok: false, msg: "Esperando que escanees el QR en localhost:3000" },
          connecting: { ok: false, msg: "Conectando... espera unos segundos" },
          disconnected: { ok: false, msg: "Desconectado. Arranca el bot: npm run start:bot" },
        } as const;
        const info = states[row.status as keyof typeof states] ?? {
          ok: false,
          msg: `Estado desconocido: ${row.status}`,
        };
        check(`Estado: ${row.status}`, info.ok, info.ok ? undefined : info.msg);
      }
    } catch (err) {
      check(
        "Lectura de DB",
        false,
        `Error: ${err instanceof Error ? err.message : String(err)}. ¿Está el bot corriendo y bloqueando la DB?`
      );
    }
  }
}

// ============================================================
// 4. Carpetas runtime
// ============================================================
console.log("");
console.log(`${COLORS.bold}4. Carpetas runtime${COLORS.reset}`);
{
  const authExists = fs.existsSync(path.resolve(process.cwd(), "auth"));
  check(
    "Carpeta auth/ existe",
    authExists,
    "La sesión Baileys se guarda aquí. Si no existe, escanea QR la primera vez"
  );

  const promptsNegocio = fs.existsSync(path.resolve(process.cwd(), "prompts", "negocio.md"));
  check(
    "prompts/negocio.md (personalizado)",
    promptsNegocio,
    "Ejecuta /personaliza en Claude Code para adaptar el agente a tu negocio"
  );
}

// ============================================================
// 5. Procesos zombies (solo Windows)
// ============================================================
if (process.platform === "win32") {
  console.log("");
  console.log(`${COLORS.bold}5. Procesos zombies (Windows)${COLORS.reset}`);
  try {
    const output = execSync('tasklist /FI "IMAGENAME eq node.exe" /FO CSV', {
      encoding: "utf-8",
    });
    const nodeCount = (output.match(/node\.exe/g) ?? []).length;
    check(
      `Procesos node.exe activos: ${nodeCount}`,
      nodeCount <= 3,
      nodeCount > 3
        ? `Demasiados procesos node corriendo. Posibles zombies de tsx. Mata con: tasklist | findstr node, luego taskkill /PID <X> /F`
        : undefined
    );
  } catch {
    // Ignorar si tasklist no está disponible
  }
}

// ============================================================
// Cierre
// ============================================================
console.log("");
if (issues.length === 0) {
  console.log(`${COLORS.green}${COLORS.bold}Diagnóstico OK.${COLORS.reset} El kit está sano.`);
  process.exit(0);
} else {
  console.log(`${COLORS.red}${COLORS.bold}${issues.length} problema(s) detectado(s).${COLORS.reset}`);
  console.log(`${COLORS.dim}Sigue las flechas amarillas (→) para arreglarlos.${COLORS.reset}`);
  console.log("");
  console.log(`Si te quedas atascado, escribe ${COLORS.bold}/setup${COLORS.reset} en Claude Code o pide ayuda en las sesiones del domingo.`);
  process.exit(1);
}
```

**Ruta: `scripts/wizard.ts`**

```typescript
// CLI wizard de setup como fallback para quien no use Claude Code.
// Ejecutar con: npm run wizard

import "./env-loader";
import fs from "node:fs";
import path from "node:path";
import { execSync, spawn } from "node:child_process";
import enquirer from "enquirer";
import chalk from "chalk";
import boxen from "boxen";

const { prompt } = enquirer;

// eslint-disable-next-line @typescript-eslint/no-explicit-any
async function ask<T>(config: any): Promise<T> {
  const result = (await prompt(config)) as T;
  return result;
}

function info(msg: string): void {
  console.log(chalk.blue("ℹ"), msg);
}

function ok(msg: string): void {
  console.log(chalk.green("✓"), msg);
}

function warn(msg: string): void {
  console.log(chalk.yellow("⚠"), msg);
}

function fail(msg: string): void {
  console.log(chalk.red("✗"), msg);
}

async function main(): Promise<void> {
  console.log(
    boxen(
      chalk.bold("Asistente de instalación del Agente WhatsApp\n\n") +
        chalk.dim("Te guío en 4 pasos. Sin tocar nada técnico."),
      { padding: 1, borderColor: "cyan", borderStyle: "round" }
    )
  );
  console.log("");

  // ============================================================
  // FASE A · Validación silenciosa
  // ============================================================
  info("Comprobando sistema...");

  const nodeMajor = parseInt(process.versions.node.split(".")[0], 10);
  if (nodeMajor < 20) {
    fail(`Necesitas Node 20+. Tienes ${process.versions.node}.`);
    info("Descarga: https://nodejs.org/es/download");
    process.exit(1);
  }
  ok(`Node ${process.versions.node}`);
  ok(`SO: ${process.platform} (${process.arch})`);

  // ============================================================
  // FASE B · Instalar dependencias
  // ============================================================
  const nodeModulesExists = fs.existsSync(path.resolve(process.cwd(), "node_modules"));
  if (!nodeModulesExists) {
    info("Instalando dependencias (puede tardar 1-2 minutos)...");
    try {
      execSync("npm install", { stdio: "inherit" });
      ok("Dependencias instaladas");
    } catch {
      fail("npm install falló. Mira el error de arriba y consulta docs/07-errores-comunes.md");
      process.exit(1);
    }
  } else {
    ok("Dependencias ya instaladas");
  }

  // ============================================================
  // FASE C · OpenRouter API key
  // ============================================================
  const envLocalPath = path.resolve(process.cwd(), ".env.local");
  const envExamplePath = path.resolve(process.cwd(), ".env.example");

  let currentEnv: Record<string, string> = {};
  if (fs.existsSync(envLocalPath)) {
    const text = fs.readFileSync(envLocalPath, "utf-8");
    for (const line of text.split(/\r?\n/)) {
      const trimmed = line.trim();
      if (!trimmed || trimmed.startsWith("#")) continue;
      const eq = trimmed.indexOf("=");
      if (eq < 0) continue;
      currentEnv[trimmed.slice(0, eq)] = trimmed.slice(eq + 1);
    }
  } else if (fs.existsSync(envExamplePath)) {
    fs.copyFileSync(envExamplePath, envLocalPath);
    info(".env.local creado desde .env.example");
  }

  const hasKey =
    currentEnv.OPENROUTER_API_KEY &&
    currentEnv.OPENROUTER_API_KEY !== "" &&
    !currentEnv.OPENROUTER_API_KEY.includes("tu-api-key-aqui");

  if (!hasKey) {
    console.log("");
    info("Necesitas una API key de OpenRouter (es la pasarela al modelo de IA)");
    info("Sácala aquí: https://openrouter.ai/keys");
    console.log("");

    const { apiKey } = await ask<{ apiKey: string }>({
      type: "input",
      name: "apiKey",
      message: "Pega tu API key de OpenRouter (empieza por sk-or-v1-):",
      validate: (value: string) => {
        if (!value.startsWith("sk-or-")) {
          return "Una API key de OpenRouter empieza por sk-or-v1- o sk-or-";
        }
        return true;
      },
    });

    currentEnv.OPENROUTER_API_KEY = apiKey.trim();
    if (!currentEnv.OPENROUTER_MODEL || currentEnv.OPENROUTER_MODEL === "") {
      currentEnv.OPENROUTER_MODEL = "openai/gpt-4o-mini";
    }

    // Escribir .env.local conservando comentarios del .env.example si existe
    let baseContent = "";
    if (fs.existsSync(envExamplePath)) {
      baseContent = fs.readFileSync(envExamplePath, "utf-8");
    }

    // Sustituir las líneas con los valores actuales
    let newContent = baseContent;
    for (const [key, value] of Object.entries(currentEnv)) {
      const regex = new RegExp(`^${key}=.*$`, "m");
      if (regex.test(newContent)) {
        newContent = newContent.replace(regex, `${key}=${value}`);
      } else {
        newContent += `\n${key}=${value}`;
      }
    }
    fs.writeFileSync(envLocalPath, newContent);
    ok("API key guardada en .env.local");
  } else {
    ok("API key de OpenRouter ya configurada");
  }

  // ============================================================
  // FASE D · Arrancar bot + dashboard
  // ============================================================
  console.log("");
  info("Voy a arrancar el bot y el dashboard.");
  info("Cuando aparezca el QR en http://localhost:3000, escanéalo con WhatsApp.");
  info("(WhatsApp → Configuración → Dispositivos vinculados → Vincular un dispositivo)");
  console.log("");

  const { confirma } = await ask<{ confirma: boolean }>({
    type: "confirm",
    name: "confirma",
    message: "¿Listo para arrancar?",
    initial: true,
  });

  if (!confirma) {
    info("Cuando estés listo: npm run start:all");
    process.exit(0);
  }

  console.log("");
  ok("Arrancando... (Ctrl+C para parar)");
  console.log("");

  const cmd = process.platform === "win32" ? "npm.cmd" : "npm";
  spawn(cmd, ["run", "start:all"], { stdio: "inherit", shell: false });
}

main().catch((err) => {
  fail(`Error inesperado: ${err instanceof Error ? err.message : String(err)}`);
  process.exit(1);
});
```

---

## FASE 4 — Dashboard (Next.js App Router)

### 4.1 Rutas API (VERBATIM — tocan la base de datos)

**Ruta: `src/app/api/connection/status/route.ts`**

```typescript
import { NextResponse } from "next/server";
import QRCode from "qrcode";
import { getConnectionState } from "@/lib/db";

// Esta ruta lee de SQLite. No se debe evaluar en build time.
export const dynamic = "force-dynamic";

export async function GET(): Promise<NextResponse> {
  const state = getConnectionState();

  // API defensiva: mostrar el QR si existe qr_string AUNQUE el status no sea exactamente 'qr'.
  // Race condition: el bot pasa por 'qr' → 'connecting' muy rápido y el frontend nunca lo ve.
  const shouldShowQr =
    !!state.qr_string &&
    (state.status === "qr" || state.status === "connecting");

  if (shouldShowQr && state.qr_string) {
    const qrPng = await QRCode.toDataURL(state.qr_string, {
      width: 320,
      margin: 2,
      errorCorrectionLevel: "M",
    });
    return NextResponse.json({
      status: "qr",
      qrPng,
      phone: state.phone,
      updatedAt: state.updated_at,
    });
  }

  return NextResponse.json({
    status: state.status,
    phone: state.phone,
    updatedAt: state.updated_at,
  });
}
```

**Ruta: `src/app/api/connection/disconnect/route.ts`**

```typescript
import { NextResponse } from "next/server";
import fs from "node:fs";
import path from "node:path";
import { setConnectionState } from "@/lib/db";

export const dynamic = "force-dynamic";

const AUTH_DIR = path.resolve(process.cwd(), "auth");
const DATA_DIR = path.resolve(process.cwd(), "data");
const RESTART_FLAG = path.join(DATA_DIR, ".restart");

export async function POST(): Promise<NextResponse> {
  setConnectionState({
    status: "disconnected",
    qr_string: null,
    phone: null,
  });

  // Borrar la sesión de Baileys (cross-platform)
  if (fs.existsSync(AUTH_DIR)) {
    fs.rmSync(AUTH_DIR, { recursive: true, force: true });
  }

  // Crear flag para que el proceso del bot reinicie
  if (!fs.existsSync(DATA_DIR)) {
    fs.mkdirSync(DATA_DIR, { recursive: true });
  }
  fs.writeFileSync(RESTART_FLAG, "");

  return NextResponse.json({ ok: true });
}
```

**Ruta: `src/app/api/conversations/route.ts`**

```typescript
import { NextResponse } from "next/server";
import { listConversations } from "@/lib/db";

export const dynamic = "force-dynamic";

export async function GET(): Promise<NextResponse> {
  const conversations = listConversations();
  return NextResponse.json({ conversations });
}
```

**Ruta: `src/app/api/conversations/[conversationId]/route.ts`**

```typescript
import { NextResponse, type NextRequest } from "next/server";
import { deleteConversation } from "@/lib/db";

export const dynamic = "force-dynamic";

interface RouteContext {
  params: Promise<{ conversationId: string }>;
}

export async function DELETE(
  _req: NextRequest,
  { params }: RouteContext
): Promise<NextResponse> {
  const { conversationId } = await params;
  const id = parseInt(conversationId, 10);

  if (Number.isNaN(id)) {
    return NextResponse.json({ ok: false, error: "id inválido" }, { status: 400 });
  }

  deleteConversation(id);
  return NextResponse.json({ ok: true });
}
```

**Ruta: `src/app/api/messages/[conversationId]/route.ts`**

```typescript
import { NextResponse, type NextRequest } from "next/server";
import {
  getConversationById,
  getMessages,
  insertMessage,
  enqueueOutbox,
} from "@/lib/db";

export const dynamic = "force-dynamic";

interface RouteContext {
  params: Promise<{ conversationId: string }>;
}

export async function GET(
  _req: NextRequest,
  { params }: RouteContext
): Promise<NextResponse> {
  const { conversationId } = await params;
  const id = parseInt(conversationId, 10);

  if (Number.isNaN(id)) {
    return NextResponse.json({ ok: false, error: "id inválido" }, { status: 400 });
  }

  const messages = getMessages(id, 200);
  return NextResponse.json({ messages });
}

export async function POST(
  req: NextRequest,
  { params }: RouteContext
): Promise<NextResponse> {
  const { conversationId } = await params;
  const id = parseInt(conversationId, 10);

  if (Number.isNaN(id)) {
    return NextResponse.json({ ok: false, error: "id inválido" }, { status: 400 });
  }

  const conv = getConversationById(id);
  if (!conv) {
    return NextResponse.json({ ok: false, error: "conversación no encontrada" }, { status: 404 });
  }

  const body = (await req.json()) as { content?: string };
  const content = (body.content ?? "").trim();
  if (content === "") {
    return NextResponse.json({ ok: false, error: "contenido vacío" }, { status: 400 });
  }

  // 1) Insertar el mensaje como 'human' (visible inmediatamente en el dashboard)
  const messageId = insertMessage(id, "human", content);

  // 2) Encolar en outbox para que el bot lo envíe por WhatsApp
  enqueueOutbox(id, conv.phone, content);

  return NextResponse.json({ ok: true, messageId });
}
```

**Ruta: `src/app/api/mode/[conversationId]/route.ts`**

```typescript
import { NextResponse, type NextRequest } from "next/server";
import { setMode, type ConversationMode } from "@/lib/db";

export const dynamic = "force-dynamic";

interface RouteContext {
  params: Promise<{ conversationId: string }>;
}

export async function POST(
  req: NextRequest,
  { params }: RouteContext
): Promise<NextResponse> {
  const { conversationId } = await params;
  const id = parseInt(conversationId, 10);

  if (Number.isNaN(id)) {
    return NextResponse.json({ ok: false, error: "id inválido" }, { status: 400 });
  }

  const body = (await req.json()) as { mode?: string };
  const mode = body.mode;

  if (mode !== "AI" && mode !== "HUMAN") {
    return NextResponse.json(
      { ok: false, error: "mode debe ser 'AI' o 'HUMAN'" },
      { status: 400 }
    );
  }

  setMode(id, mode as ConversationMode);
  return NextResponse.json({ ok: true });
}
```

**Ruta: `src/app/api/stats/route.ts`**

```typescript
import { NextResponse, type NextRequest } from "next/server";
import {
  getPedidosDesde,
  getStatsConversaciones,
  getStatsBot,
  type Pedido,
  type PedidoItem,
} from "@/lib/db";
import { airtableConfigurado, listarInfoDeAirtable } from "@/lib/airtable";

export const dynamic = "force-dynamic";

type Rango = "hoy" | "7d" | "30d";

/** Convierte el rango pedido en el epoch (segundos) desde el que contar. */
function sinceEpochDe(rango: Rango): number {
  if (rango === "hoy") {
    const d = new Date();
    d.setHours(0, 0, 0, 0);
    return Math.floor(d.getTime() / 1000);
  }
  const dias = rango === "7d" ? 7 : 30;
  return Math.floor(Date.now() / 1000) - dias * 86400;
}

/** Normaliza un estado ("🟢 Entregado" → "entregado") para comparar sin emojis/tildes. */
function normalizar(estado: string): string {
  return estado
    .normalize("NFD")
    .replace(/[̀-ͯ]/g, "")
    .replace(/[^a-zA-Z\s]/g, "")
    .trim()
    .toLowerCase();
}

const ETIQUETA_METODO: Record<string, string> = {
  efectivo: "💵 Efectivo",
  tarjeta: "💳 Tarjeta",
  mercadopago: "📱 Mercado Pago",
  sin: "Sin especificar",
};

/** Traduce la etiqueta de Airtable ("💳 Tarjeta") a la clave interna; null si no aplica. */
function metodoDesdeAirtable(label?: string): "efectivo" | "tarjeta" | "mercadopago" | null {
  if (!label) return null;
  const s = normalizar(label);
  if (s.includes("efectivo")) return "efectivo";
  if (s.includes("tarjeta")) return "tarjeta";
  if (s.includes("mercado") || s.includes("transfer") || s.trim() === "mp") return "mercadopago";
  return null; // "sin especificar" u otro → usar el valor local
}

function parsearItems(json: string): PedidoItem[] {
  try {
    const arr = JSON.parse(json) as PedidoItem[];
    return Array.isArray(arr) ? arr : [];
  } catch {
    return [];
  }
}

export async function GET(req: NextRequest): Promise<NextResponse> {
  const rangoParam = req.nextUrl.searchParams.get("range");
  const rango: Rango =
    rangoParam === "7d" || rangoParam === "30d" ? rangoParam : "hoy";
  const since = sinceEpochDe(rango);

  const pedidos = getPedidosDesde(since);
  const conversaciones = getStatsConversaciones(since);
  const bot = getStatsBot();

  // Estado y método de pago de cada pedido: se leen de Airtable (donde el equipo
  // los gestiona/corrige a mano), uniendo por id. Si Airtable no está disponible,
  // degradamos al valor local sin romper.
  const infoMap = await listarInfoDeAirtable();
  const estadosDisponibles = infoMap.size > 0;

  // --- Agregados de pedidos ---
  const porEstado = new Map<string, number>();
  const porTipo = { domicilio: 0, recoger: 0 };
  const metodoCount = new Map<string, number>();
  const caja = { efectivo: 0, tarjeta: 0, mercadopago: 0, sin: 0 };
  const productos = new Map<string, { cantidad: number; total: number }>();

  let ingresos = 0;
  let noCancelados = 0;

  for (const p of pedidos as Pedido[]) {
    const info = infoMap.get(p.id);
    const estadoRaw = info?.estado ?? "🔴 Nuevo";
    const esCancelado = normalizar(estadoRaw).includes("cancel");

    porEstado.set(estadoRaw, (porEstado.get(estadoRaw) ?? 0) + 1);

    if (p.tipo === "domicilio") porTipo.domicilio += 1;
    else porTipo.recoger += 1;

    // Si el dueño puso un método de pago válido en Airtable, manda sobre el local.
    const metodo = (metodoDesdeAirtable(info?.metodoPago) ?? p.metodo_pago ?? "sin") as
      | keyof typeof caja
      | "sin";
    const metodoKey = metodo in caja ? metodo : "sin";
    metodoCount.set(metodoKey, (metodoCount.get(metodoKey) ?? 0) + 1);

    if (!esCancelado) {
      ingresos += p.total;
      noCancelados += 1;
      caja[metodoKey as keyof typeof caja] += p.total;

      for (const it of parsearItems(p.items)) {
        const prev = productos.get(it.producto) ?? { cantidad: 0, total: 0 };
        prev.cantidad += it.cantidad;
        prev.total += it.cantidad * it.precio;
        productos.set(it.producto, prev);
      }
    }
  }

  const topProductos = [...productos.entries()]
    .map(([producto, v]) => ({ producto, cantidad: v.cantidad, total: Math.round(v.total * 100) / 100 }))
    .sort((a, b) => b.cantidad - a.cantidad)
    .slice(0, 5);

  const porMetodo = (["efectivo", "tarjeta", "mercadopago", "sin"] as const)
    .map((m) => ({
      metodo: m,
      label: ETIQUETA_METODO[m],
      n: metodoCount.get(m) ?? 0,
      total: Math.round(caja[m] * 100) / 100,
    }))
    .filter((x) => x.n > 0);

  const porEstadoArr = [...porEstado.entries()]
    .map(([label, n]) => ({ label, n }))
    .sort((a, b) => b.n - a.n);

  return NextResponse.json({
    rango,
    generadoEn: Date.now(),
    airtableConfigurado: airtableConfigurado(),
    estadosDisponibles,
    pedidos: {
      total: pedidos.length,
      ingresos: Math.round(ingresos * 100) / 100,
      ticketMedio: noCancelados > 0 ? Math.round((ingresos / noCancelados) * 100) / 100 : 0,
      porEstado: porEstadoArr,
      porTipo,
      porMetodo,
      caja: {
        efectivo: Math.round(caja.efectivo * 100) / 100,
        tarjeta: Math.round(caja.tarjeta * 100) / 100,
        mercadopago: Math.round(caja.mercadopago * 100) / 100,
        sinEspecificar: Math.round(caja.sin * 100) / 100,
      },
      topProductos,
    },
    conversaciones,
    bot,
  });
}
```

### 4.2 Shell de la app (VERBATIM)

**Ruta: `src/app/layout.tsx`**

```tsx
import type { Metadata } from "next";
import { Unbounded, DM_Sans } from "next/font/google";
import "./globals.css";

const dmSans = DM_Sans({
  subsets: ["latin"],
  weight: ["400", "500", "700"],
  variable: "--font-body",
  display: "swap",
});

const unbounded = Unbounded({
  subsets: ["latin"],
  weight: ["600", "700", "800"],
  variable: "--font-display",
  display: "swap",
});

export const metadata: Metadata = {
  title: "Hay Equipo IA · Agente WhatsApp",
  description: "Panel de control del agente de IA conectado a WhatsApp",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es" className={`${dmSans.variable} ${unbounded.variable}`}>
      <body className="antialiased">{children}</body>
    </html>
  );
}
```

**Ruta: `src/app/page.tsx`**

```tsx
import ConnectionGate from "@/components/ConnectionGate";

export default function Home() {
  return <ConnectionGate />;
}
```

**Ruta: `src/app/globals.css`**

```css
@import "tailwindcss";

/* ============================================================
   Hay Equipo IA — Design tokens aplicados al panel
   (fuentes cargadas con next/font en layout.tsx)
   ============================================================ */

@theme {
  --color-brand-blue: #0057ff;
  --color-brand-cyan: #00d8ff;
  --color-brand-ocean: #0870ff;
  --color-accent-cyan: #0cc0df;
  --color-accent-teal: #08c29a;
  --color-base: #171717;
  --color-surface: #1a1a1a;
  --color-elevated: #232323;
  --color-success: #19a96b;
  --color-warning: #ffb800;
  --color-error: #ff4d6a;
}

:root {
  /* Backgrounds */
  --bg-base: #141414;
  --bg-surface: #1a1a1a;
  --bg-elevated: #242424;
  --bg-overlay: #2e2e2e;

  /* Texto */
  --fg-primary: #ffffff;
  --fg-secondary: #e8edf8;
  --fg-muted: #9fa8b8;
  --fg-disabled: #5b6472;

  /* Marca */
  --brand-blue: #0057ff;
  --brand-ocean: #0870ff;
  --brand-cyan: #00d8ff;
  --accent-cyan: #0cc0df;
  --accent-teal: #08c29a;
  --brand-gradient: linear-gradient(100deg, #0057ff 0%, #0870ff 45%, #00d8ff 100%);

  /* Semántico */
  --color-success: #19a96b;
  --color-warning: #ffb800;
  --color-error: #ff4d6a;

  /* Bordes */
  --border-default: rgba(255, 255, 255, 0.08);
  --border-subtle: rgba(255, 255, 255, 0.05);
  --border-active: rgba(0, 216, 255, 0.5);

  /* Glass */
  --glass-bg: rgba(26, 32, 53, 0.55);
  --glass-border: rgba(0, 216, 255, 0.14);
  --glass-blur: blur(16px);

  /* Radios */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 20px;
  --radius-xl: 32px;
  --radius-full: 9999px;

  /* Sombras / glow */
  --shadow-1: 0 1px 3px rgba(0, 0, 0, 0.3);
  --shadow-2: 0 4px 16px rgba(0, 87, 255, 0.18);
  --shadow-3: 0 8px 32px rgba(0, 87, 255, 0.3);
  --shadow-glow: 0 0 24px rgba(0, 216, 255, 0.35);
  --shadow-glow-sm: 0 0 12px rgba(0, 216, 255, 0.28);

  /* Animación */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-base: 300ms;
}

html,
body {
  height: 100%;
}

body {
  font-family: var(--font-body), "DM Sans", -apple-system, BlinkMacSystemFont, sans-serif;
  background-color: var(--bg-base);
  color: var(--fg-primary);
  /* Fondo firma: blobs de glow cian/azul "encendidos desde dentro" */
  background-image:
    radial-gradient(ellipse 60% 50% at 15% 0%, rgba(0, 87, 255, 0.18) 0%, transparent 55%),
    radial-gradient(ellipse 50% 45% at 100% 30%, rgba(0, 216, 255, 0.12) 0%, transparent 55%),
    radial-gradient(ellipse 55% 45% at 50% 100%, rgba(12, 192, 223, 0.08) 0%, transparent 60%);
  background-attachment: fixed;
}

/* Tipografías de rol */
.font-display {
  font-family: var(--font-display), "Unbounded", sans-serif;
  letter-spacing: -0.02em;
}

/* Utilidades de marca */
.text-gradient {
  background: var(--brand-gradient);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
}

.brand-gradient-bg {
  background: var(--brand-gradient);
}

.glass {
  background: var(--glass-bg);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  border: 1px solid var(--glass-border);
}

.card-surface {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-default);
}

.glow-ring:focus-visible {
  outline: none;
  border-color: var(--border-active);
  box-shadow: var(--shadow-glow-sm);
}

/* Scrollbar discreta, tinte de marca */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: rgba(0, 216, 255, 0.14);
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 216, 255, 0.28);
}

/* Animaciones */
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-up {
  animation: fade-up 0.4s var(--ease-out-expo) both;
}

@keyframes glow-pulse {
  0%, 100% {
    opacity: 0.65;
  }
  50% {
    opacity: 1;
  }
}
.animate-glow-pulse {
  animation: glow-pulse 2.4s ease-in-out infinite;
}
```

### 4.3 Componentes React (VERBATIM)

La UI sondea las rutas API cada ~2s. `ConnectionGate` decide entre mostrar el QR o el dashboard según `/api/connection/status`. `Dashboard` tiene dos pestañas (Conversaciones / Estadísticas). `ConversationPanel` permite alternar modo IA/HUMANO por conversación y, en modo HUMANO, escribir respuestas. `Stats` es una rejilla de widgets configurable con preferencias en `localStorage`.

**Ruta: `src/components/Sparkle.tsx`**

```tsx
"use client";

/**
 * Isotipo de marca de Hay Equipo IA: estrella/sparkle de 4 puntas con gradiente.
 * Reconstruido como SVG (los assets 3D originales no viajan en el kit).
 */
export default function Sparkle({
  size = 22,
  className = "",
}: {
  size?: number;
  className?: string;
}) {
  const id = "heia-spark";
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      className={className}
      aria-hidden="true"
    >
      <defs>
        <linearGradient id={id} x1="0" y1="0" x2="24" y2="24" gradientUnits="userSpaceOnUse">
          <stop stopColor="#0057FF" />
          <stop offset="0.5" stopColor="#0870FF" />
          <stop offset="1" stopColor="#00D8FF" />
        </linearGradient>
      </defs>
      <path
        d="M12 0C12.6 6.1 17.9 11.4 24 12C17.9 12.6 12.6 17.9 12 24C11.4 17.9 6.1 12.6 0 12C6.1 11.4 11.4 6.1 12 0Z"
        fill={`url(#${id})`}
      />
    </svg>
  );
}
```

**Ruta: `src/components/ConnectionGate.tsx`**

```tsx
"use client";

import { useEffect, useState } from "react";
import QRScreen from "./QRScreen";
import Dashboard from "./Dashboard";

type Status = "disconnected" | "qr" | "connecting" | "connected" | "unknown";

interface StatusPayload {
  status: Status;
  qrPng?: string;
  phone?: string | null;
}

export default function ConnectionGate() {
  const [status, setStatus] = useState<Status>("unknown");
  const [qrPng, setQrPng] = useState<string | null>(null);
  const [phone, setPhone] = useState<string | null>(null);

  useEffect(() => {
    let mounted = true;

    async function poll() {
      try {
        const res = await fetch("/api/connection/status", { cache: "no-store" });
        if (!res.ok) throw new Error(`status ${res.status}`);
        const data = (await res.json()) as StatusPayload;
        if (!mounted) return;
        setStatus(data.status);
        setQrPng(data.qrPng ?? null);
        setPhone(data.phone ?? null);
      } catch {
        if (mounted) setStatus("unknown");
      }
    }

    poll();
    const interval = setInterval(poll, 2000);
    return () => {
      mounted = false;
      clearInterval(interval);
    };
  }, []);

  if (status === "connected") {
    return <Dashboard phone={phone} />;
  }

  return <QRScreen status={status} qrPng={qrPng} />;
}
```

**Ruta: `src/components/QRScreen.tsx`**

```tsx
"use client";

import { useEffect, useState } from "react";
import Sparkle from "./Sparkle";

interface QRScreenProps {
  status: "disconnected" | "qr" | "connecting" | "unknown";
  qrPng: string | null;
}

export default function QRScreen({ status, qrPng }: QRScreenProps) {
  const [elapsed, setElapsed] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => setElapsed((s) => s + 1), 1000);
    return () => clearInterval(interval);
  }, []);

  return (
    <main className="flex min-h-screen items-center justify-center p-6">
      <div className="glass w-full max-w-md animate-fade-up rounded-[var(--radius-xl)] p-8 shadow-[var(--shadow-3)]">
        <header className="mb-6 text-center">
          <div className="mb-4 flex items-center justify-center gap-2.5">
            <Sparkle size={28} className="animate-glow-pulse" />
            <span className="font-display text-[15px] font-bold text-gradient">Hay Equipo IA</span>
          </div>
          <h1 className="font-display text-[26px] font-bold text-[var(--fg-primary)]">
            Conectar WhatsApp
          </h1>
          <p className="mt-2 text-[13px] text-[var(--fg-muted)]">
            Escanea el código con tu WhatsApp para activar el agente
          </p>
        </header>

        {qrPng && (
          <div className="mb-6 flex items-center justify-center rounded-[var(--radius-lg)] bg-white p-4 shadow-[var(--shadow-glow)]">
            {/* eslint-disable-next-line @next/next/no-img-element */}
            <img
              src={qrPng}
              alt="Código QR para conectar WhatsApp"
              className="h-auto w-full max-w-xs"
            />
          </div>
        )}

        {!qrPng && (
          <div className="mb-6 flex aspect-square items-center justify-center rounded-[var(--radius-lg)] border border-[var(--border-default)] bg-white/[0.02]">
            <div className="text-center">
              <div
                className="mx-auto mb-3 h-8 w-8 animate-spin rounded-full border-2 border-white/10"
                style={{ borderTopColor: "var(--brand-cyan)" }}
              />
              <p className="text-[13px] text-[var(--fg-muted)]">
                {status === "connecting" && "Conectando…"}
                {status === "disconnected" && "Esperando al bot…"}
                {status === "unknown" && "Cargando…"}
                {status === "qr" && "Generando QR…"}
              </p>
            </div>
          </div>
        )}

        <div className="space-y-2 text-[13px]">
          <p className="font-semibold text-[var(--fg-secondary)]">Cómo escanear:</p>
          <ol className="space-y-1.5 text-[var(--fg-muted)]">
            {[
              "Abre WhatsApp en tu móvil",
              "Ajustes → Dispositivos vinculados",
              "Toca Vincular un dispositivo",
              "Escanea el QR de esta pantalla",
            ].map((step, i) => (
              <li key={i} className="flex items-center gap-2.5">
                <span
                  className="flex h-5 w-5 shrink-0 items-center justify-center rounded-full text-[11px] font-bold text-white"
                  style={{ background: "var(--brand-gradient)" }}
                >
                  {i + 1}
                </span>
                {step}
              </li>
            ))}
          </ol>
        </div>

        {elapsed > 60 && (
          <div
            className="mt-6 rounded-[var(--radius-md)] border px-3 py-2.5 text-[13px]"
            style={{
              borderColor: "rgba(255,184,0,0.35)",
              backgroundColor: "rgba(255,184,0,0.08)",
              color: "var(--color-warning)",
            }}
          >
            ¿Llevas más de 1 minuto? El QR puede haber caducado. Recarga la página.
          </div>
        )}
      </div>
    </main>
  );
}
```

**Ruta: `src/components/DashboardHeader.tsx`**

```tsx
"use client";

import { useState } from "react";
import Sparkle from "./Sparkle";

type Tab = "chats" | "stats";

interface DashboardHeaderProps {
  phone: string | null;
  activeTab: Tab;
  onTabChange: (tab: Tab) => void;
}

const TABS: Array<{ id: Tab; label: string }> = [
  { id: "chats", label: "Conversaciones" },
  { id: "stats", label: "Estadísticas" },
];

export default function DashboardHeader({ phone, activeTab, onTabChange }: DashboardHeaderProps) {
  const [disconnecting, setDisconnecting] = useState(false);

  async function handleDisconnect() {
    const confirmed = confirm(
      "¿Seguro que quieres desconectar? Tendrás que escanear el QR otra vez."
    );
    if (!confirmed) return;

    setDisconnecting(true);
    try {
      await fetch("/api/connection/disconnect", { method: "POST" });
      window.location.reload();
    } catch {
      setDisconnecting(false);
      alert("Error al desconectar. Inténtalo de nuevo.");
    }
  }

  return (
    <header className="glass sticky top-0 z-20 flex items-center justify-between px-6 py-3.5 border-b border-[var(--border-default)]">
      {/* Marca */}
      <div className="flex items-center gap-3">
        <Sparkle size={26} className="animate-glow-pulse drop-shadow-[0_0_10px_rgba(0,216,255,0.4)]" />
        <div className="leading-tight">
          <div className="font-display text-[15px] font-bold text-gradient">Hay Equipo IA</div>
          <div className="text-[11px] tracking-wide text-[var(--fg-muted)]">
            Agente de WhatsApp
          </div>
        </div>
      </div>

      {/* Pestañas */}
      <nav className="flex items-center gap-1 rounded-full border border-[var(--border-default)] bg-white/[0.03] p-1">
        {TABS.map((t) => (
          <button
            key={t.id}
            onClick={() => onTabChange(t.id)}
            className={`rounded-full px-4 py-1.5 text-[13px] font-medium transition-all duration-200 ${
              activeTab === t.id
                ? "bg-[var(--brand-ocean)] text-white"
                : "text-[var(--fg-muted)] hover:text-[var(--fg-secondary)]"
            }`}
          >
            {t.label}
          </button>
        ))}
      </nav>

      {/* Estado + acción */}
      <div className="flex items-center gap-4">
        <div className="flex items-center gap-2.5 rounded-full border border-[var(--border-default)] bg-white/[0.03] px-3.5 py-1.5">
          <span className="relative flex h-2 w-2">
            <span
              className="absolute inline-flex h-full w-full rounded-full opacity-70 animate-ping"
              style={{ backgroundColor: "var(--color-success)" }}
            />
            <span
              className="relative inline-flex h-2 w-2 rounded-full"
              style={{ backgroundColor: "var(--color-success)" }}
            />
          </span>
          <span className="text-[13px] font-medium text-[var(--fg-secondary)]">Conectado</span>
          {phone && (
            <span className="text-[12px] text-[var(--fg-muted)] tabular-nums">· +{phone}</span>
          )}
        </div>

        <button
          onClick={handleDisconnect}
          disabled={disconnecting}
          className="rounded-full border border-[var(--border-default)] px-4 py-1.5 text-[13px] font-medium text-[var(--fg-muted)] transition-all duration-200 hover:border-[var(--color-error)]/50 hover:text-[var(--color-error)] disabled:opacity-50"
        >
          {disconnecting ? "Desconectando…" : "Desconectar"}
        </button>
      </div>
    </header>
  );
}
```

**Ruta: `src/components/Dashboard.tsx`**

```tsx
"use client";

import { useEffect, useState } from "react";
import DashboardHeader from "./DashboardHeader";
import ConversationList from "./ConversationList";
import ConversationPanel from "./ConversationPanel";
import Stats from "./Stats";

interface DashboardProps {
  phone: string | null;
}

export interface ConversationItem {
  id: number;
  phone: string;
  name: string | null;
  mode: "AI" | "HUMAN";
  last_message_at: number | null;
  last_message_preview: string | null;
}

export default function Dashboard({ phone }: DashboardProps) {
  const [conversations, setConversations] = useState<ConversationItem[]>([]);
  const [selectedId, setSelectedId] = useState<number | null>(null);
  const [activeTab, setActiveTab] = useState<"chats" | "stats">("chats");

  async function refresh() {
    try {
      const res = await fetch("/api/conversations", { cache: "no-store" });
      if (!res.ok) return;
      const data = (await res.json()) as { conversations: ConversationItem[] };
      setConversations(data.conversations);
      if (selectedId === null && data.conversations.length > 0) {
        setSelectedId(data.conversations[0].id);
      }
    } catch {
      // silenciar
    }
  }

  useEffect(() => {
    refresh();
    const interval = setInterval(refresh, 2000);
    return () => clearInterval(interval);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  const selected = conversations.find((c) => c.id === selectedId) ?? null;

  return (
    <main className="flex h-screen flex-col overflow-hidden">
      <DashboardHeader phone={phone} activeTab={activeTab} onTabChange={setActiveTab} />
      {activeTab === "chats" ? (
        <div className="grid min-h-0 flex-1 grid-cols-[340px_minmax(0,1fr)]">
          <ConversationList
            conversations={conversations}
            selectedId={selectedId}
            onSelect={setSelectedId}
            onRefresh={refresh}
          />
          <ConversationPanel conversation={selected} onRefresh={refresh} />
        </div>
      ) : (
        <Stats />
      )}
    </main>
  );
}
```

**Ruta: `src/components/ConversationList.tsx`**

```tsx
"use client";

import type { ConversationItem } from "./Dashboard";

interface ConversationListProps {
  conversations: ConversationItem[];
  selectedId: number | null;
  onSelect: (id: number) => void;
  onRefresh: () => void;
}

function formatRelative(timestamp: number | null): string {
  if (!timestamp) return "";
  const now = Math.floor(Date.now() / 1000);
  const diff = now - timestamp;
  if (diff < 60) return "ahora";
  if (diff < 3600) return `${Math.floor(diff / 60)} min`;
  if (diff < 86400) return `${Math.floor(diff / 3600)} h`;
  return `${Math.floor(diff / 86400)} d`;
}

function initials(name: string | null, phone: string): string {
  if (name && name.trim() !== "") {
    const parts = name.trim().split(/\s+/);
    return (parts[0][0] + (parts[1]?.[0] ?? "")).toUpperCase();
  }
  return phone.slice(-2);
}

export default function ConversationList({
  conversations,
  selectedId,
  onSelect,
}: ConversationListProps) {
  return (
    <aside className="flex flex-col overflow-hidden border-r border-[var(--border-default)] bg-[var(--bg-surface)]/60">
      <div className="sticky top-0 z-10 flex items-center justify-between px-4 py-3.5 backdrop-blur border-b border-[var(--border-subtle)]">
        <h2 className="font-display text-[13px] font-semibold text-[var(--fg-secondary)]">
          Conversaciones
        </h2>
        <span className="rounded-full bg-white/[0.06] px-2 py-0.5 text-[11px] font-medium text-[var(--fg-muted)] tabular-nums">
          {conversations.length}
        </span>
      </div>

      <div className="flex-1 overflow-y-auto">
        {conversations.length === 0 && (
          <div className="px-6 py-10 text-center text-[13px] leading-relaxed text-[var(--fg-muted)]">
            Aún no hay conversaciones. Escríbele al número conectado desde otro WhatsApp para verlas aquí.
          </div>
        )}

        <ul className="p-2">
          {conversations.map((c) => {
            const isSelected = c.id === selectedId;
            const isAI = c.mode === "AI";
            return (
              <li key={c.id}>
                <button
                  onClick={() => onSelect(c.id)}
                  className={`group mb-1 flex w-full items-start gap-3 rounded-[var(--radius-md)] px-3 py-2.5 text-left transition-all duration-200 ${
                    isSelected
                      ? "bg-white/[0.06] shadow-[inset_0_0_0_1px_var(--border-active)]"
                      : "hover:bg-white/[0.035]"
                  }`}
                >
                  {/* Avatar */}
                  <div className="relative shrink-0">
                    <div
                      className="flex h-10 w-10 items-center justify-center rounded-full text-[13px] font-bold text-white"
                      style={{
                        background: isSelected
                          ? "var(--brand-gradient)"
                          : "rgba(255,255,255,0.06)",
                        boxShadow: isSelected ? "var(--shadow-glow-sm)" : "none",
                      }}
                    >
                      {initials(c.name, c.phone)}
                    </div>
                    <span
                      className="absolute -bottom-0.5 -right-0.5 h-3 w-3 rounded-full border-2"
                      style={{
                        borderColor: "var(--bg-surface)",
                        backgroundColor: isAI ? "var(--accent-cyan)" : "var(--color-warning)",
                      }}
                    />
                  </div>

                  {/* Contenido */}
                  <div className="min-w-0 flex-1">
                    <div className="flex items-center justify-between gap-2">
                      <span className="truncate text-[14px] font-semibold text-[var(--fg-primary)]">
                        {c.name ?? `+${c.phone}`}
                      </span>
                      <span className="shrink-0 text-[11px] text-[var(--fg-muted)] tabular-nums">
                        {formatRelative(c.last_message_at)}
                      </span>
                    </div>
                    <div className="mt-0.5 flex items-center gap-2">
                      <span
                        className={`shrink-0 rounded-full px-1.5 py-[1px] text-[9px] font-bold uppercase tracking-wider ${
                          isAI ? "text-[#00d8ff]" : "text-[var(--color-warning)]"
                        }`}
                        style={{
                          backgroundColor: isAI
                            ? "rgba(0,216,255,0.1)"
                            : "rgba(255,184,0,0.12)",
                        }}
                      >
                        {isAI ? "IA" : "Humano"}
                      </span>
                      <span className="truncate text-[12px] text-[var(--fg-muted)]">
                        {c.last_message_preview ?? "—"}
                      </span>
                    </div>
                  </div>
                </button>
              </li>
            );
          })}
        </ul>
      </div>
    </aside>
  );
}
```

**Ruta: `src/components/MessageBubble.tsx`**

```tsx
"use client";

interface MessageBubbleProps {
  role: "user" | "assistant" | "human";
  content: string;
  timestamp: number;
}

function formatTime(ts: number): string {
  const d = new Date(ts * 1000);
  return d.toLocaleTimeString("es-ES", { hour: "2-digit", minute: "2-digit" });
}

export default function MessageBubble({ role, content, timestamp }: MessageBubbleProps) {
  // Entrantes (cliente) → izquierda, glass
  if (role === "user") {
    return (
      <div className="mb-3 flex animate-fade-up justify-start">
        <div className="max-w-[76%] rounded-[var(--radius-lg)] rounded-bl-md border border-[var(--border-default)] bg-white/[0.05] px-4 py-2.5">
          <div className="whitespace-pre-wrap text-[14px] leading-relaxed text-[var(--fg-secondary)]">
            {content}
          </div>
          <div className="mt-1 text-right text-[10px] text-[var(--fg-muted)] tabular-nums">
            {formatTime(timestamp)}
          </div>
        </div>
      </div>
    );
  }

  // Salientes: IA (gradiente marca) o Humano (teal)
  const isAI = role === "assistant";
  return (
    <div className="mb-3 flex animate-fade-up justify-end">
      <div
        className="max-w-[76%] rounded-[var(--radius-lg)] rounded-br-md px-4 py-2.5 text-white"
        style={
          isAI
            ? {
                background: "var(--brand-gradient)",
                boxShadow: "var(--shadow-2)",
              }
            : {
                background: "rgba(8,194,154,0.16)",
                border: "1px solid rgba(8,194,154,0.4)",
              }
        }
      >
        <div
          className="mb-1 flex items-center gap-1.5 text-[10px] font-bold uppercase tracking-wider"
          style={{ color: isAI ? "rgba(255,255,255,0.85)" : "var(--accent-teal)" }}
        >
          <span
            className="inline-block h-1.5 w-1.5 rounded-full"
            style={{ backgroundColor: isAI ? "#fff" : "var(--accent-teal)" }}
          />
          {isAI ? "Agente IA" : "Humano"}
        </div>
        <div
          className="whitespace-pre-wrap text-[14px] leading-relaxed"
          style={{ color: isAI ? "#fff" : "var(--fg-secondary)" }}
        >
          {content}
        </div>
        <div
          className="mt-1 text-right text-[10px] tabular-nums"
          style={{ color: isAI ? "rgba(255,255,255,0.7)" : "var(--fg-muted)" }}
        >
          {formatTime(timestamp)}
        </div>
      </div>
    </div>
  );
}
```

**Ruta: `src/components/ModeToggle.tsx`**

```tsx
"use client";

interface ModeToggleProps {
  mode: "AI" | "HUMAN";
  onChange: (mode: "AI" | "HUMAN") => void;
}

export default function ModeToggle({ mode, onChange }: ModeToggleProps) {
  const isAI = mode === "AI";
  return (
    <div className="inline-flex rounded-full border border-[var(--border-default)] bg-white/[0.03] p-0.5">
      <button
        onClick={() => onChange("AI")}
        className="rounded-full px-3.5 py-1.5 text-[12px] font-semibold transition-all duration-200"
        style={
          isAI
            ? { background: "var(--brand-gradient)", color: "#fff", boxShadow: "var(--shadow-glow-sm)" }
            : { color: "var(--fg-muted)" }
        }
      >
        Modo IA
      </button>
      <button
        onClick={() => onChange("HUMAN")}
        className="rounded-full px-3.5 py-1.5 text-[12px] font-semibold transition-all duration-200"
        style={
          !isAI
            ? { background: "rgba(8,194,154,0.9)", color: "#fff" }
            : { color: "var(--fg-muted)" }
        }
      >
        Modo Humano
      </button>
    </div>
  );
}
```

**Ruta: `src/components/ConversationPanel.tsx`**

```tsx
"use client";

import { useEffect, useRef, useState } from "react";
import type { ConversationItem } from "./Dashboard";
import MessageBubble from "./MessageBubble";
import ModeToggle from "./ModeToggle";
import Sparkle from "./Sparkle";

interface Message {
  id: number;
  conversation_id: number;
  role: "user" | "assistant" | "human";
  content: string;
  created_at: number;
}

interface ConversationPanelProps {
  conversation: ConversationItem | null;
  onRefresh: () => void;
}

function initials(name: string | null, phone: string): string {
  if (name && name.trim() !== "") {
    const parts = name.trim().split(/\s+/);
    return (parts[0][0] + (parts[1]?.[0] ?? "")).toUpperCase();
  }
  return phone.slice(-2);
}

export default function ConversationPanel({
  conversation,
  onRefresh,
}: ConversationPanelProps) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState("");
  const [sending, setSending] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);
  // ¿El usuario está mirando el fondo del chat? Si subió a leer mensajes
  // antiguos, NO forzamos scroll en cada actualización del poll.
  const atBottomRef = useRef(true);
  const prevConvId = useRef<number | null>(null);

  function handleScroll() {
    const el = scrollRef.current;
    if (!el) return;
    const dist = el.scrollHeight - el.scrollTop - el.clientHeight;
    atBottomRef.current = dist < 80;
  }

  useEffect(() => {
    if (!conversation) {
      setMessages([]);
      return;
    }

    let mounted = true;
    async function load() {
      try {
        const res = await fetch(`/api/messages/${conversation!.id}`, {
          cache: "no-store",
        });
        if (!res.ok) return;
        const data = (await res.json()) as { messages: Message[] };
        if (mounted) setMessages(data.messages);
      } catch {
        // silenciar
      }
    }

    load();
    const interval = setInterval(load, 2000);
    return () => {
      mounted = false;
      clearInterval(interval);
    };
  }, [conversation]);

  useEffect(() => {
    const el = scrollRef.current;
    if (!el) return;
    // Al cambiar de conversación: saltar al fondo una vez.
    if (prevConvId.current !== (conversation?.id ?? null)) {
      prevConvId.current = conversation?.id ?? null;
      el.scrollTop = el.scrollHeight;
      atBottomRef.current = true;
      return;
    }
    // Mismo chat: solo autoscroll si el usuario ya estaba al fondo.
    if (atBottomRef.current) {
      el.scrollTop = el.scrollHeight;
    }
  }, [messages, conversation]);

  async function handleModeChange(newMode: "AI" | "HUMAN") {
    if (!conversation) return;
    await fetch(`/api/mode/${conversation.id}`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ mode: newMode }),
    });
    onRefresh();
  }

  async function handleSend() {
    if (!conversation || !input.trim() || sending) return;
    setSending(true);
    try {
      await fetch(`/api/messages/${conversation.id}`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ content: input.trim() }),
      });
      setInput("");
      onRefresh();
    } finally {
      setSending(false);
    }
  }

  async function handleDelete() {
    if (!conversation) return;
    const confirmed = confirm(
      `¿Borrar la conversación con ${conversation.name ?? `+${conversation.phone}`}? Esta acción no se puede deshacer.`
    );
    if (!confirmed) return;
    await fetch(`/api/conversations/${conversation.id}`, { method: "DELETE" });
    onRefresh();
  }

  if (!conversation) {
    return (
      <section className="flex flex-col items-center justify-center gap-4 text-center">
        <Sparkle size={40} className="opacity-40" />
        <div>
          <div className="font-display text-[15px] font-semibold text-[var(--fg-secondary)]">
            Selecciona una conversación
          </div>
          <div className="mt-1 text-[13px] text-[var(--fg-muted)]">
            Elige un chat de la izquierda para ver los mensajes.
          </div>
        </div>
      </section>
    );
  }

  const isHuman = conversation.mode === "HUMAN";

  return (
    <section className="flex flex-col overflow-hidden">
      {/* Header del chat */}
      <header className="glass flex items-center justify-between border-b border-[var(--border-default)] px-5 py-3">
        <div className="flex items-center gap-3">
          <div
            className="flex h-10 w-10 items-center justify-center rounded-full text-[13px] font-bold text-white"
            style={{ background: "var(--brand-gradient)", boxShadow: "var(--shadow-glow-sm)" }}
          >
            {initials(conversation.name, conversation.phone)}
          </div>
          <div className="leading-tight">
            <div className="text-[15px] font-semibold text-[var(--fg-primary)]">
              {conversation.name ?? `+${conversation.phone}`}
            </div>
            <div className="text-[12px] text-[var(--fg-muted)] tabular-nums">
              +{conversation.phone}
            </div>
          </div>
        </div>
        <div className="flex items-center gap-3">
          <ModeToggle mode={conversation.mode} onChange={handleModeChange} />
          <button
            onClick={handleDelete}
            className="rounded-full border border-[var(--border-default)] px-3.5 py-1.5 text-[12px] font-medium text-[var(--fg-muted)] transition-all duration-200 hover:border-[var(--color-error)]/50 hover:text-[var(--color-error)]"
          >
            Borrar
          </button>
        </div>
      </header>

      {/* Mensajes */}
      <div ref={scrollRef} onScroll={handleScroll} className="flex-1 overflow-y-auto px-5 py-5">
        {messages.length === 0 && (
          <div className="py-12 text-center text-[13px] text-[var(--fg-muted)]">
            Sin mensajes todavía
          </div>
        )}
        {messages.map((m) => (
          <MessageBubble
            key={m.id}
            role={m.role}
            content={m.content}
            timestamp={m.created_at}
          />
        ))}
      </div>

      {/* Input */}
      <footer className="glass border-t border-[var(--border-default)] p-3">
        {isHuman ? (
          <div className="flex items-end gap-2">
            <textarea
              value={input}
              onChange={(e) => setInput(e.target.value)}
              onKeyDown={(e) => {
                if (e.key === "Enter" && !e.shiftKey) {
                  e.preventDefault();
                  handleSend();
                }
              }}
              placeholder="Escribe tu respuesta…"
              rows={2}
              className="glow-ring flex-1 resize-none rounded-[var(--radius-md)] border border-[var(--border-default)] bg-white/[0.03] px-3.5 py-2.5 text-[14px] text-[var(--fg-primary)] placeholder:text-[var(--fg-muted)] transition-colors"
            />
            <button
              onClick={handleSend}
              disabled={sending || !input.trim()}
              className="rounded-[var(--radius-md)] px-5 py-2.5 text-[14px] font-semibold text-white transition-all duration-200 hover:brightness-110 disabled:cursor-not-allowed disabled:opacity-40"
              style={{ background: "var(--brand-gradient)", boxShadow: "var(--shadow-glow-sm)" }}
            >
              {sending ? "…" : "Enviar"}
            </button>
          </div>
        ) : (
          <div className="flex items-center justify-center gap-2 py-2 text-center text-[12px] text-[var(--fg-muted)]">
            <span
              className="inline-block h-1.5 w-1.5 rounded-full"
              style={{ backgroundColor: "var(--accent-cyan)" }}
            />
            El agente IA responde solo. Cambia a{" "}
            <strong className="text-[var(--fg-secondary)]">Modo Humano</strong> para escribir tú.
          </div>
        )}
      </footer>
    </section>
  );
}
```

**Ruta: `src/components/Stats.tsx`**

```tsx
"use client";

import { useCallback, useEffect, useRef, useState } from "react";

// ------------------------------------------------------------------
// Tipos (reflejan la respuesta de /api/stats)
// ------------------------------------------------------------------
type Rango = "hoy" | "7d" | "30d";

interface StatsData {
  rango: Rango;
  generadoEn: number;
  airtableConfigurado: boolean;
  estadosDisponibles: boolean;
  pedidos: {
    total: number;
    ingresos: number;
    ticketMedio: number;
    porEstado: Array<{ label: string; n: number }>;
    porTipo: { domicilio: number; recoger: number };
    porMetodo: Array<{ metodo: string; label: string; n: number; total: number }>;
    caja: { efectivo: number; tarjeta: number; mercadopago: number; sinEspecificar: number };
    topProductos: Array<{ producto: string; cantidad: number; total: number }>;
  };
  conversaciones: {
    totalConversaciones: number;
    conversacionesActivas: number;
    activasIA: number;
    activasHumano: number;
    conversacionesPorDia: Array<{ dia: string; n: number }>;
    conversacionesConPedido: number;
  };
  bot: {
    mensajesBot: number;
    totalConversaciones: number;
    conversacionesSinHumano: number;
    ventasBot: number;
    plataBot: number;
  };
}

const RANGOS: Array<{ id: Rango; label: string }> = [
  { id: "hoy", label: "Hoy" },
  { id: "7d", label: "7 días" },
  { id: "30d", label: "30 días" },
];

const CYAN = "#00d8ff";

// ------------------------------------------------------------------
// Widgets configurables: el usuario elige cuáles ver. La selección se
// guarda en localStorage (por navegador).
// ------------------------------------------------------------------
type WidgetId =
  | "kpi_ingresos"
  | "kpi_pedidos"
  | "kpi_ticket"
  | "kpi_conversion"
  | "caja"
  | "estado"
  | "tipo"
  | "metodo"
  | "productos"
  | "bot_perf"
  | "conv_kpis"
  | "conv_modo"
  | "conv_dias";

const WIDGETS: Array<{ id: WidgetId; label: string; group: "Pedidos" | "Bot" | "Conversaciones" }> = [
  { id: "kpi_ingresos", label: "Ingresos del período", group: "Pedidos" },
  { id: "kpi_pedidos", label: "Nº de pedidos", group: "Pedidos" },
  { id: "kpi_ticket", label: "Ticket medio", group: "Pedidos" },
  { id: "kpi_conversion", label: "Conversión", group: "Pedidos" },
  { id: "caja", label: "Plata por medio de cobro", group: "Pedidos" },
  { id: "estado", label: "Pedidos por estado", group: "Pedidos" },
  { id: "tipo", label: "Entrega vs retiro", group: "Pedidos" },
  { id: "metodo", label: "Pedidos por método de pago", group: "Pedidos" },
  { id: "productos", label: "Producto más vendido", group: "Pedidos" },
  { id: "bot_perf", label: "Rendimiento del bot (histórico)", group: "Bot" },
  { id: "conv_kpis", label: "Resumen de conversaciones", group: "Conversaciones" },
  { id: "conv_modo", label: "Conversaciones: bot vs humano", group: "Conversaciones" },
  { id: "conv_dias", label: "Conversaciones por día", group: "Conversaciones" },
];

const STORAGE_KEY = "stats-widgets-v2";
const DEFAULT_VISIBLE: Record<WidgetId, boolean> = WIDGETS.reduce(
  (acc, w) => ({ ...acc, [w.id]: true }),
  {} as Record<WidgetId, boolean>
);

// ------------------------------------------------------------------
// Helpers de formato
// ------------------------------------------------------------------
function fmtDinero(n: number): string {
  return "$" + n.toLocaleString("es", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
}
function fmtNum(n: number): string {
  return n.toLocaleString("es");
}
function fmtDiaCorto(iso: string): string {
  const [, m, d] = iso.split("-");
  return `${Number(d)}/${Number(m)}`;
}

/** Color de estado (encoding de estado, siempre acompañado de su etiqueta). */
function colorEstado(label: string): string {
  const s = label
    .normalize("NFD")
    .replace(/[̀-ͯ]/g, "")
    .toLowerCase();
  if (s.includes("cancel")) return "var(--fg-muted)";
  if (s.includes("entreg")) return "var(--color-success)";
  if (s.includes("list")) return CYAN;
  if (s.includes("prepar")) return "var(--color-warning)";
  if (s.includes("nuevo")) return "var(--color-error)";
  return "var(--brand-ocean)";
}

// ------------------------------------------------------------------
// Piezas reutilizables
// ------------------------------------------------------------------
function StatCard({
  label,
  value,
  sub,
  accent,
}: {
  label: string;
  value: string;
  sub?: string;
  accent?: boolean;
}) {
  return (
    <div className="card-surface rounded-[var(--radius-md)] p-4">
      <div className="text-[11px] font-medium uppercase tracking-wide text-[var(--fg-muted)]">
        {label}
      </div>
      <div
        className={`mt-1.5 font-display text-[26px] font-bold leading-none tabular-nums ${
          accent ? "text-gradient" : "text-[var(--fg-primary)]"
        }`}
      >
        {value}
      </div>
      {sub && <div className="mt-1 text-[12px] text-[var(--fg-muted)]">{sub}</div>}
    </div>
  );
}

function SectionCard({ title, aside, children }: { title: string; aside?: string; children: React.ReactNode }) {
  return (
    <section className="card-surface rounded-[var(--radius-lg)] p-5">
      <div className="mb-4 flex items-baseline justify-between gap-3">
        <h3 className="font-display text-[15px] font-bold text-[var(--fg-secondary)]">{title}</h3>
        {aside && <span className="text-[12px] text-[var(--fg-muted)]">{aside}</span>}
      </div>
      {children}
    </section>
  );
}

/** Barra horizontal: etiqueta a la izquierda, pista + valor a la derecha. */
function BarRow({
  label,
  value,
  max,
  color = CYAN,
  valueLabel,
}: {
  label: string;
  value: number;
  max: number;
  color?: string;
  valueLabel?: string;
}) {
  const pct = max > 0 ? Math.max(2, (value / max) * 100) : 0;
  return (
    <div className="flex items-center gap-3 py-1.5" title={`${label}: ${valueLabel ?? value}`}>
      <div className="w-28 shrink-0 truncate text-[13px] text-[var(--fg-secondary)]">{label}</div>
      <div className="h-2.5 flex-1 rounded-full bg-white/[0.06]">
        <div
          className="h-full rounded-full transition-[width] duration-500"
          style={{ width: `${pct}%`, backgroundColor: color }}
        />
      </div>
      <div className="w-16 shrink-0 text-right text-[13px] font-semibold tabular-nums text-[var(--fg-primary)]">
        {valueLabel ?? fmtNum(value)}
      </div>
    </div>
  );
}

/** Mini gráfico de barras verticales (mensajes por día). */
function MiniBars({ data }: { data: Array<{ dia: string; n: number }> }) {
  if (data.length === 0) {
    return <div className="text-[13px] text-[var(--fg-muted)]">Sin mensajes en este período.</div>;
  }
  const max = Math.max(...data.map((d) => d.n), 1);
  return (
    <div className="flex h-28 items-end gap-1.5">
      {data.map((d) => (
        <div key={d.dia} className="flex min-w-0 flex-1 flex-col items-center gap-1" title={`${d.dia}: ${d.n} mensajes`}>
          <div
            className="w-full rounded-t-[4px] transition-[height] duration-500"
            style={{ height: `${Math.max(3, (d.n / max) * 100)}%`, backgroundColor: CYAN }}
          />
          <span className="truncate text-[10px] text-[var(--fg-muted)]">{fmtDiaCorto(d.dia)}</span>
        </div>
      ))}
    </div>
  );
}

/** Panel desplegable para elegir qué widgets se muestran. */
function PanelPersonalizar({
  visible,
  onToggle,
  onTodos,
  onClose,
}: {
  visible: Record<WidgetId, boolean>;
  onToggle: (id: WidgetId) => void;
  onTodos: (v: boolean) => void;
  onClose: () => void;
}) {
  const grupos: Array<"Pedidos" | "Bot" | "Conversaciones"> = ["Pedidos", "Bot", "Conversaciones"];
  return (
    <>
      {/* backdrop para cerrar al hacer clic fuera */}
      <div className="fixed inset-0 z-40" onClick={onClose} />
      <div className="absolute right-0 top-full z-50 mt-2 w-72 rounded-[var(--radius-md)] border border-[var(--border-default)] bg-[var(--bg-elevated)] p-3 shadow-[var(--shadow-3)]">
        <div className="mb-2 flex items-center justify-between">
          <span className="text-[12px] font-semibold uppercase tracking-wide text-[var(--fg-muted)]">
            Qué mostrar
          </span>
          <div className="flex gap-2 text-[12px]">
            <button className="text-[var(--brand-cyan)] hover:underline" onClick={() => onTodos(true)}>
              Todo
            </button>
            <button className="text-[var(--fg-muted)] hover:underline" onClick={() => onTodos(false)}>
              Nada
            </button>
          </div>
        </div>
        <div className="max-h-[60vh] overflow-y-auto">
          {grupos.map((g) => (
            <div key={g} className="mb-2">
              <div className="mb-1 px-1 text-[11px] font-semibold text-[var(--fg-muted)]">{g}</div>
              {WIDGETS.filter((w) => w.group === g).map((w) => (
                <label
                  key={w.id}
                  className="flex cursor-pointer items-center gap-2.5 rounded-[var(--radius-sm)] px-2 py-1.5 text-[13px] text-[var(--fg-secondary)] hover:bg-white/[0.04]"
                >
                  <input
                    type="checkbox"
                    checked={visible[w.id]}
                    onChange={() => onToggle(w.id)}
                    className="h-4 w-4 shrink-0"
                    style={{ accentColor: "var(--brand-ocean)" }}
                  />
                  {w.label}
                </label>
              ))}
            </div>
          ))}
        </div>
      </div>
    </>
  );
}

// ------------------------------------------------------------------
// Componente principal
// ------------------------------------------------------------------
export default function Stats() {
  const [rango, setRango] = useState<Rango>("hoy");
  const [data, setData] = useState<StatsData | null>(null);
  const [cargando, setCargando] = useState(false);

  // Visibilidad de widgets (persistida en localStorage).
  const [visible, setVisible] = useState<Record<WidgetId, boolean>>(DEFAULT_VISIBLE);
  const [panelAbierto, setPanelAbierto] = useState(false);
  const cargadoRef = useRef(false);

  useEffect(() => {
    try {
      const s = localStorage.getItem(STORAGE_KEY);
      if (s) setVisible({ ...DEFAULT_VISIBLE, ...JSON.parse(s) });
    } catch {
      // ignorar
    }
    cargadoRef.current = true;
  }, []);

  useEffect(() => {
    if (!cargadoRef.current) return;
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(visible));
    } catch {
      // ignorar
    }
  }, [visible]);

  const toggle = (id: WidgetId) => setVisible((v) => ({ ...v, [id]: !v[id] }));
  const setTodos = (val: boolean) =>
    setVisible(WIDGETS.reduce((acc, w) => ({ ...acc, [w.id]: val }), {} as Record<WidgetId, boolean>));
  const show = (id: WidgetId) => visible[id];

  const refresh = useCallback(async (r: Rango) => {
    setCargando(true);
    try {
      const res = await fetch(`/api/stats?range=${r}`, { cache: "no-store" });
      if (res.ok) setData((await res.json()) as StatsData);
    } catch {
      // silenciar: se mantiene el último dato válido
    } finally {
      setCargando(false);
    }
  }, []);

  useEffect(() => {
    refresh(rango);
    const interval = setInterval(() => refresh(rango), 30000);
    return () => clearInterval(interval);
  }, [rango, refresh]);

  if (!data) {
    return (
      <div className="flex h-full items-center justify-center text-[var(--fg-muted)]">
        Cargando estadísticas…
      </div>
    );
  }

  const { pedidos, conversaciones: conv } = data;
  const conversion =
    conv.conversacionesActivas > 0
      ? Math.round((conv.conversacionesConPedido / conv.conversacionesActivas) * 100)
      : null;
  const bot = data.bot;
  const maxEstado = Math.max(...pedidos.porEstado.map((e) => e.n), 1);
  const maxMetodo = Math.max(...pedidos.porMetodo.map((m) => m.n), 1);
  const maxTipo = Math.max(pedidos.porTipo.domicilio, pedidos.porTipo.recoger, 1);
  const maxProd = Math.max(...pedidos.topProductos.map((p) => p.cantidad), 1);
  const maxModo = Math.max(conv.activasIA, conv.activasHumano, 1);
  const pctAutonomas =
    bot.totalConversaciones > 0
      ? Math.round((bot.conversacionesSinHumano / bot.totalConversaciones) * 100)
      : null;

  const anyKpi = show("kpi_ingresos") || show("kpi_pedidos") || show("kpi_ticket") || show("kpi_conversion");
  const anyPedidoCard = show("estado") || show("tipo") || show("metodo") || show("productos");
  const anyConv = show("conv_kpis") || show("conv_modo") || show("conv_dias");
  const nadaVisible = !anyKpi && !show("caja") && !anyPedidoCard && !show("bot_perf") && !anyConv;

  return (
    <div className="min-h-0 flex-1 overflow-y-auto px-6 py-5">
      {/* Barra de control */}
      <div className="mb-5 flex items-center justify-between gap-4">
        <div className="flex items-center gap-1 rounded-full border border-[var(--border-default)] bg-white/[0.03] p-1">
          {RANGOS.map((r) => (
            <button
              key={r.id}
              onClick={() => setRango(r.id)}
              className={`rounded-full px-3.5 py-1.5 text-[13px] font-medium transition-all duration-200 ${
                rango === r.id
                  ? "bg-[var(--brand-ocean)] text-white"
                  : "text-[var(--fg-muted)] hover:text-[var(--fg-secondary)]"
              }`}
            >
              {r.label}
            </button>
          ))}
        </div>

        <div className="flex items-center gap-2">
          <div className="relative">
            <button
              onClick={() => setPanelAbierto((o) => !o)}
              className={`rounded-full border px-4 py-1.5 text-[13px] font-medium transition-all ${
                panelAbierto
                  ? "border-[var(--border-active)] text-[var(--fg-secondary)]"
                  : "border-[var(--border-default)] text-[var(--fg-muted)] hover:text-[var(--fg-secondary)]"
              }`}
            >
              ⚙ Personalizar
            </button>
            {panelAbierto && (
              <PanelPersonalizar
                visible={visible}
                onToggle={toggle}
                onTodos={setTodos}
                onClose={() => setPanelAbierto(false)}
              />
            )}
          </div>
          <button
            onClick={() => refresh(rango)}
            disabled={cargando}
            className="rounded-full border border-[var(--border-default)] px-4 py-1.5 text-[13px] font-medium text-[var(--fg-muted)] transition-all hover:text-[var(--fg-secondary)] disabled:opacity-50"
          >
            {cargando ? "Actualizando…" : "↻ Actualizar"}
          </button>
        </div>
      </div>

      {nadaVisible && (
        <div className="card-surface rounded-[var(--radius-lg)] p-8 text-center text-[var(--fg-muted)]">
          No hay nada seleccionado. Abrí <span className="text-[var(--fg-secondary)]">⚙ Personalizar</span> y elegí qué querés ver.
        </div>
      )}

      {/* KPIs cabecera */}
      {anyKpi && (
        <div className="mb-5 grid grid-cols-2 gap-3 lg:grid-cols-4">
          {show("kpi_ingresos") && (
            <StatCard label="Ingresos del período" value={fmtDinero(pedidos.ingresos)} accent />
          )}
          {show("kpi_pedidos") && <StatCard label="Pedidos" value={fmtNum(pedidos.total)} />}
          {show("kpi_ticket") && <StatCard label="Ticket medio" value={fmtDinero(pedidos.ticketMedio)} />}
          {show("kpi_conversion") && (
            <StatCard
              label="Conversión"
              value={conversion === null ? "—" : `${conversion}%`}
              sub="conversaciones que pidieron"
            />
          )}
        </div>
      )}

      {/* Caja por medio de cobro */}
      {show("caja") && (
        <div className="mb-5">
          <h2 className="mb-2 text-[12px] font-semibold uppercase tracking-wide text-[var(--fg-muted)]">
            Plata por medio de cobro (excluye cancelados)
          </h2>
          <div className="grid grid-cols-2 gap-3 lg:grid-cols-4">
            <StatCard label="💵 Efectivo (caja)" value={fmtDinero(pedidos.caja.efectivo)} />
            <StatCard label="💳 Tarjeta" value={fmtDinero(pedidos.caja.tarjeta)} />
            <StatCard label="📱 Mercado Pago" value={fmtDinero(pedidos.caja.mercadopago)} />
            <StatCard label="Sin especificar" value={fmtDinero(pedidos.caja.sinEspecificar)} />
          </div>
        </div>
      )}

      {/* Desgloses de pedidos */}
      {anyPedidoCard && (
        <div className="mb-5 grid grid-cols-1 gap-4 lg:grid-cols-2">
          {show("estado") && (
            <SectionCard title="Pedidos por estado" aside="desde Airtable">
              {!data.estadosDisponibles ? (
                <p className="text-[13px] leading-relaxed text-[var(--fg-muted)]">
                  {data.airtableConfigurado
                    ? "No se pudieron leer los estados de Airtable. Revisa que el token tenga permiso de lectura (data.records:read) y que la columna Estado tenga opciones."
                    : "Conecta Airtable para ver los estados de los pedidos (nuevo, en preparación, entregado…)."}
                </p>
              ) : pedidos.porEstado.length === 0 ? (
                <p className="text-[13px] text-[var(--fg-muted)]">Sin pedidos en este período.</p>
              ) : (
                pedidos.porEstado.map((e) => (
                  <BarRow key={e.label} label={e.label} value={e.n} max={maxEstado} color={colorEstado(e.label)} />
                ))
              )}
            </SectionCard>
          )}

          {show("tipo") && (
            <SectionCard title="Entrega vs retiro">
              <BarRow label="🛵 Domicilio" value={pedidos.porTipo.domicilio} max={maxTipo} />
              <BarRow label="🏠 Recoger" value={pedidos.porTipo.recoger} max={maxTipo} />
            </SectionCard>
          )}

          {show("metodo") && (
            <SectionCard title="Pedidos por método de pago">
              {pedidos.porMetodo.length === 0 ? (
                <p className="text-[13px] text-[var(--fg-muted)]">Sin pedidos en este período.</p>
              ) : (
                pedidos.porMetodo.map((m) => (
                  <BarRow
                    key={m.metodo}
                    label={m.label}
                    value={m.n}
                    max={maxMetodo}
                    valueLabel={`${m.n} · ${fmtDinero(m.total)}`}
                  />
                ))
              )}
            </SectionCard>
          )}

          {show("productos") && (
            <SectionCard title="Producto más vendido" aside="top 5 por unidades">
              {pedidos.topProductos.length === 0 ? (
                <p className="text-[13px] text-[var(--fg-muted)]">Sin ventas en este período.</p>
              ) : (
                pedidos.topProductos.map((p) => (
                  <BarRow
                    key={p.producto}
                    label={p.producto}
                    value={p.cantidad}
                    max={maxProd}
                    valueLabel={`${p.cantidad} u · ${fmtDinero(p.total)}`}
                  />
                ))
              )}
            </SectionCard>
          )}
        </div>
      )}

      {/* Rendimiento del bot (histórico, no depende del rango) */}
      {show("bot_perf") && (
        <div className="mb-5">
          <h2 className="mb-2 text-[12px] font-semibold uppercase tracking-wide text-[var(--fg-muted)]">
            Rendimiento del bot · histórico (todo el tiempo)
          </h2>
          <div className="grid grid-cols-2 gap-3 lg:grid-cols-4">
            <StatCard
              label="🤖 Ventas cerradas por el bot"
              value={fmtNum(bot.ventasBot)}
              sub="sin pasar a un humano"
            />
            <StatCard label="💰 Plata generada por el bot" value={fmtDinero(bot.plataBot)} accent />
            <StatCard
              label="Resueltas sin humano"
              value={pctAutonomas === null ? "—" : `${pctAutonomas}%`}
              sub={`${fmtNum(bot.conversacionesSinHumano)} de ${fmtNum(bot.totalConversaciones)} chats`}
            />
            <StatCard label="Mensajes respondidos por el bot" value={fmtNum(bot.mensajesBot)} />
          </div>
        </div>
      )}

      {/* Conversaciones (dependiente del rango) */}
      {anyConv && (
        <h2 className="mb-2 text-[12px] font-semibold uppercase tracking-wide text-[var(--fg-muted)]">
          Conversaciones
        </h2>
      )}
      {show("conv_kpis") && (
        <div className="mb-4 grid grid-cols-2 gap-3 lg:grid-cols-4">
          <StatCard label="Contactos totales" value={fmtNum(conv.totalConversaciones)} />
          <StatCard label="Conversaciones en el período" value={fmtNum(conv.conversacionesActivas)} />
          <StatCard label="Terminaron en pedido" value={fmtNum(conv.conversacionesConPedido)} />
        </div>
      )}

      {(show("conv_modo") || show("conv_dias")) && (
        <div className="grid grid-cols-1 gap-4 lg:grid-cols-2">
          {show("conv_modo") && (
            <SectionCard title="Conversaciones: bot vs humano" aside="en el período">
              <BarRow label="🤖 Con el bot" value={conv.activasIA} max={maxModo} />
              <BarRow label="🧑 Con humano" value={conv.activasHumano} max={maxModo} color="var(--color-warning)" />
            </SectionCard>
          )}
          {show("conv_dias") && (
            <SectionCard title="Conversaciones por día">
              <MiniBars data={conv.conversacionesPorDia} />
            </SectionCard>
          )}
        </div>
      )}
    </div>
  );
}
```

**Validación Fase 4:** ejecuta `npm run typecheck`. Debe pasar sin errores. Si algún import falla, revisa que copiaste todos los archivos de las fases 2–4 con sus rutas exactas. Luego `npm run build` debe compilar el dashboard sin errores.

---

## FASE 5 — Prompts del negocio (datos, no código)

La personalidad del agente sale de `prompts/negocio.md` + la tabla `productos`. Crea las plantillas y ejemplos, y un negocio/menú de arranque (café de ejemplo "Café Pits") para poder probar de inmediato. El usuario los cambiará luego con `/personaliza`.

**Ruta: `prompts/README.md`**

```markdown
# Carpeta `prompts/`

Aquí vive la "personalidad" de tu agente. En vez de tocar código TypeScript, el agente lee este archivo Markdown al arrancar y lo inyecta en el system prompt del LLM.

## Archivos

| Archivo | Para qué |
|---|---|
| `negocio.md` | **EL TUYO.** Se autorrellena con `/personaliza`. Si no existe, el agente usa un prompt genérico |
| `negocio.example.md` | Plantilla vacía con las 6 secciones que el agente espera |
| `ejemplos/agencia-ia.md` | Ejemplo completo: agencia de IA que califica leads |
| `ejemplos/ecommerce.md` | Ejemplo completo: tienda online con consulta de stock |
| `ejemplos/infoproducto.md` | Ejemplo completo: vendedor de cursos online |

## Cómo crear/cambiar tu `negocio.md`

### Opción A · Con Claude Code (recomendado)

Escribe `/personaliza` en Claude Code. Te hará 6 preguntas y rellena el archivo por ti.

### Opción B · Manual

1. Copia `negocio.example.md` a `negocio.md`
2. Rellena las 6 secciones a mano
3. Reinicia el bot (`npm run start:all`)

### Opción C · Copia un ejemplo

1. Copia `ejemplos/agencia-ia.md` (o el que más se parezca a tu caso) a `negocio.md`
2. Cambia los datos para que encajen con TU negocio
3. Reinicia el bot

## Cómo se usa el archivo

`src/lib/system-prompt.ts` lee `negocio.md` al arrancar y lo inyecta en el system prompt que se le pasa al LLM. Si cambias `negocio.md`, necesitas reiniciar el bot para que cargue los nuevos datos.

## Reglas

- Escribe en **lenguaje natural**, no en código
- Sé **concreto**: en vez de "ayudo a empresas", di "ayudo a agencias de marketing de 5-20 empleados a automatizar reportes mensuales"
- Las preguntas de calificación deben ser **2-4 máximo**: el lead no quiere que le entrevisten
- Define con claridad qué hace al agente derivar a humano (precios específicos, casos especiales, quejas)
```

**Ruta: `prompts/negocio.example.md`**

```markdown
---
nombre: <El nombre de tu local>
actividad: <Cafetería / comida rápida — una frase>
generado: <Rellena a mano o adáptalo a tu local>
---

# Datos del local

## Nombre

<Nombre completo del local. Ejemplo: "Café Aroma">

## Qué es

<En 1 frase. Ejemplo: "Cafetería de barrio con desayunos, cafés de especialidad y bocadillos para llevar y a domicilio">

## Horario

<Cuándo estáis abiertos. Ejemplo:
Lunes a viernes: 8:00 - 20:00
Sábados y domingos: 9:00 - 14:00>

## Zona de reparto

<Hasta dónde lleváis a domicilio y condiciones. Ejemplo:
Reparto a domicilio en un radio de 2 km. Pedido mínimo 8 €. Sin coste de envío a partir de 15 €.
Fuera de esa zona, solo para recoger en el local.>

## Tiempos

<Cuánto tarda un pedido. Ejemplo:
Recoger: 10-15 min. Domicilio: 25-35 min según carga.>

## Tono

<Cómo quieres que hable el agente. Ejemplo:
Cercano y rápido. Tutea al cliente. Nada de formalidades largas: la gente quiere pedir y seguir.>

## Método de pago

<Cómo pueden pagar los clientes. Ejemplo:
Efectivo y tarjeta al recoger. A domicilio: efectivo, o transferencia/Bizum al número 600 123 456.
Sin pago online por ahora.>

## Estilo de conversación

<Cómo quieres que el agente lleve la conversación y en qué orden. Ejemplo:
Escucha primero qué quiere el cliente y deja que pida a su ritmo; no interrogues.
Pregunta si es para recoger o a domicilio solo cuando ya tenga claros los productos.
Si el cliente duda, sugiérele lo más pedido. Cierra siempre confirmando el total antes de registrar.>

---

> El MENÚ no va en este archivo: vive en la base de datos (tabla `productos`).
> Cárgalo con `npm run seed:menu` y edita `scripts/seed-menu.ts` con tu carta real
> (nombre, descripción, precio, categoría y si está disponible).
```

**Ruta: `prompts/negocio.md`**

```markdown
---
nombre: Café Pits
actividad: Cafetería de barrio ambientada en las localidades más profundas de Brasil, con café de especialidad de los Yungas bolivianos, para tomar aquí, recoger y a domicilio
generado: 2026-07-12T00:00:00.000Z
---

# Datos del local

## Nombre
Café Pits

## Qué es
Cafetería de barrio ambientada en las localidades más profundas de Brasil, donde vivió Joao Pedro "Pits", una leyenda del fútbol boliviano/brasileño. Servimos café de altísima calidad de los Yungas bolivianos. Pits es la leyenda, el espíritu que vive en cada café, cada baile, cada patada, cada alacrán de sus borracheras: está inmerso en todas las tazas de café de nuestra casa.

## Horario
Martes a domingo, de 7:30 a 20:00. Lunes cerrado.

## Zona de reparto
Domicilio solo en Palermo. Pedido mínimo: 3 elementos y 7$.

## Tiempos
Domicilio: 30 minutos. Recoger en el local: 10 minutos.

## Tono
Cercano, educado y con muy buena onda. Tutea al cliente, usa emojis, y sobre todo es amable y buen tipo.

## Método de pago
Se puede pagar con Mercado Pago (MP), tarjeta o efectivo.

## Estilo de conversación
Flujo estándar: escucha el pedido, aclara dudas con el menú, pregunta si es para recoger o a domicilio, pregunta el método de pago (efectivo, tarjeta o Mercado Pago), muéstrale el desglose con el precio de cada producto y el total, confirma y registra. El método de pago es obligatorio antes de registrar.
```

**Ruta: `prompts/menu.example.json`**

```json
{
  "_comentario": "Este es el MENÚ de tu local. /personaliza lo genera por ti a partir de tus respuestas y crea prompts/menu.json. También puedes editarlo a mano y ejecutar: npm run menu:cargar",
  "productos": [
    { "nombre": "Café con leche", "precio": 1.8, "categoria": "Cafés", "descripcion": "Espresso con leche caliente", "disponible": true },
    { "nombre": "Croissant", "precio": 2.0, "categoria": "Desayunos", "descripcion": "De mantequilla, recién horneado", "disponible": true },
    { "nombre": "Zumo de naranja", "precio": 2.8, "categoria": "Bebidas", "descripcion": "Natural exprimido", "disponible": true }
  ]
}
```

**Ruta: `prompts/menu.json`**

```json
{
  "productos": [
    { "nombre": "Espresso", "precio": 2.0, "categoria": "Cafés Clásicos", "descripcion": "Intenso, aromático y con cuerpo", "disponible": true },
    { "nombre": "Espresso doble", "precio": 2.8, "categoria": "Cafés Clásicos", "descripcion": "Doble carga de café de los Yungas", "disponible": true },
    { "nombre": "Americano", "precio": 2.5, "categoria": "Cafés Clásicos", "descripcion": "Espresso con agua caliente", "disponible": true },
    { "nombre": "Cortado", "precio": 2.7, "categoria": "Cafés Clásicos", "descripcion": "Espresso con un toque de leche", "disponible": true },
    { "nombre": "Café con leche", "precio": 3.2, "categoria": "Cafés Clásicos", "descripcion": "Suave, cremoso y equilibrado", "disponible": true },
    { "nombre": "Cappuccino", "precio": 3.5, "categoria": "Cafés Clásicos", "descripcion": "Espresso, leche vaporizada y espuma", "disponible": true },
    { "nombre": "Flat white", "precio": 3.8, "categoria": "Cafés Clásicos", "descripcion": "Doble espresso con leche cremosa", "disponible": true },
    { "nombre": "Latte", "precio": 3.8, "categoria": "Cafés Clásicos", "descripcion": "Café suave con abundante leche vaporizada", "disponible": true },

    { "nombre": "El Número 10", "precio": 4.5, "categoria": "Especiales de Pits", "descripcion": "Doble espresso, leche cremosa y dulce de leche", "disponible": true },
    { "nombre": "Gol de Yungas", "precio": 4.3, "categoria": "Especiales de Pits", "descripcion": "Latte con miel, canela y un toque de cacao", "disponible": true },
    { "nombre": "Café do Pits", "precio": 4.2, "categoria": "Especiales de Pits", "descripcion": "Café filtrado, leche condensada y canela", "disponible": true },
    { "nombre": "La Bicicleta", "precio": 4.8, "categoria": "Especiales de Pits", "descripcion": "Mocha con chocolate semiamargo y crema", "disponible": true },
    { "nombre": "Clásico Boliviano", "precio": 4.7, "categoria": "Especiales de Pits", "descripcion": "Espresso, leche, api morado y canela", "disponible": true },
    { "nombre": "Palermo-Brasil", "precio": 4.6, "categoria": "Especiales de Pits", "descripcion": "Latte con coco, vainilla y cacao rallado", "disponible": true },
    { "nombre": "Tiempo Extra", "precio": 4.2, "categoria": "Especiales de Pits", "descripcion": "Triple espresso con un toque de azúcar mascabo", "disponible": true },

    { "nombre": "Iced Americano", "precio": 3.0, "categoria": "Cafés Fríos", "descripcion": "Espresso, agua fría y hielo", "disponible": true },
    { "nombre": "Iced Latte", "precio": 4.0, "categoria": "Cafés Fríos", "descripcion": "Espresso, leche y hielo", "disponible": true },
    { "nombre": "Cold Brew", "precio": 4.2, "categoria": "Cafés Fríos", "descripcion": "Café infusionado en frío durante 16 horas", "disponible": true },
    { "nombre": "Cold Brew con naranja", "precio": 4.7, "categoria": "Cafés Fríos", "descripcion": "Cold brew, naranja fresca y hielo", "disponible": true },
    { "nombre": "Frappé Pits", "precio": 5.2, "categoria": "Cafés Fríos", "descripcion": "Café, leche, hielo y dulce de leche", "disponible": true },
    { "nombre": "Mocha frío", "precio": 4.8, "categoria": "Cafés Fríos", "descripcion": "Espresso, chocolate, leche y hielo", "disponible": true },

    { "nombre": "Chocolate caliente", "precio": 3.8, "categoria": "Sin Café", "descripcion": "Cremoso y elaborado con chocolate semiamargo", "disponible": true },
    { "nombre": "Matcha latte", "precio": 4.2, "categoria": "Sin Café", "descripcion": "Matcha, leche vaporizada y un toque de miel", "disponible": true },
    { "nombre": "Chai latte", "precio": 4.0, "categoria": "Sin Café", "descripcion": "Té negro, especias y leche cremosa", "disponible": true },
    { "nombre": "Té de coca", "precio": 2.8, "categoria": "Sin Café", "descripcion": "Infusión tradicional andina", "disponible": true },
    { "nombre": "Té de frutos rojos", "precio": 2.8, "categoria": "Sin Café", "descripcion": "Aromático, suave y frutal", "disponible": true },
    { "nombre": "Mate cocido con leche", "precio": 2.7, "categoria": "Sin Café", "descripcion": "Un clásico de barrio", "disponible": true },

    { "nombre": "Medialuna de manteca", "precio": 1.5, "categoria": "Panadería", "descripcion": "Dorada, suave y recién horneada", "disponible": true },
    { "nombre": "Medialuna con jamón y queso", "precio": 3.2, "categoria": "Panadería", "descripcion": "Caliente y bien rellena", "disponible": true },
    { "nombre": "Pão de queijo", "precio": 1.8, "categoria": "Panadería", "descripcion": "Pan de queso brasileño, sin gluten", "disponible": true },
    { "nombre": "Chipá de los Yungas", "precio": 1.8, "categoria": "Panadería", "descripcion": "Chipá casero con quesos seleccionados", "disponible": true },
    { "nombre": "Croissant de almendras", "precio": 3.5, "categoria": "Panadería", "descripcion": "Relleno de crema de almendras", "disponible": true },
    { "nombre": "Roll de canela", "precio": 3.2, "categoria": "Panadería", "descripcion": "Esponjoso, con glaseado suave", "disponible": true },
    { "nombre": "Tostada con manteca y mermelada", "precio": 2.8, "categoria": "Panadería", "descripcion": "Pan artesanal tostado", "disponible": true },

    { "nombre": "Brigadeiro", "precio": 1.5, "categoria": "Dulces", "descripcion": "Clásico brasileño de chocolate", "disponible": true },
    { "nombre": "Alfajor de café", "precio": 2.8, "categoria": "Dulces", "descripcion": "Chocolate, dulce de leche y café de los Yungas", "disponible": true },
    { "nombre": "Torta tres leches", "precio": 4.2, "categoria": "Dulces", "descripcion": "Bizcocho húmedo, crema y canela", "disponible": true },
    { "nombre": "Budín de banana", "precio": 3.2, "categoria": "Dulces", "descripcion": "Banana, nueces y azúcar mascabo", "disponible": true },
    { "nombre": "Brownie amazónico", "precio": 3.8, "categoria": "Dulces", "descripcion": "Chocolate intenso y castañas", "disponible": true },
    { "nombre": "Cheesecake de maracuyá", "precio": 4.5, "categoria": "Dulces", "descripcion": "Cremoso, fresco y ligeramente ácido", "disponible": true },
    { "nombre": "Carrot cake", "precio": 4.2, "categoria": "Dulces", "descripcion": "Zanahoria, nueces y cobertura de queso crema", "disponible": true },
    { "nombre": "Açaí bowl", "precio": 6.2, "categoria": "Dulces", "descripcion": "Açaí, banana, granola, coco y frutas", "disponible": true },

    { "nombre": "Sándwich Pits", "precio": 5.8, "categoria": "Salados", "descripcion": "Pan de campo, jamón cocido, queso, tomate y rúcula", "disponible": true },
    { "nombre": "Tostado clásico", "precio": 4.2, "categoria": "Salados", "descripcion": "Jamón y queso en pan de miga", "disponible": true },
    { "nombre": "Mixto brasileño", "precio": 5.5, "categoria": "Salados", "descripcion": "Pan de queso, jamón, queso y huevo", "disponible": true },
    { "nombre": "Tostón de palta", "precio": 6.2, "categoria": "Salados", "descripcion": "Pan de masa madre, palta, huevo y semillas", "disponible": true },
    { "nombre": "Arepa de pollo", "precio": 6.5, "categoria": "Salados", "descripcion": "Pollo desmenuzado, palta y queso", "disponible": true },
    { "nombre": "Cuñapé relleno", "precio": 5.8, "categoria": "Salados", "descripcion": "Cuñapé grande con carne mechada y queso", "disponible": true },
    { "nombre": "Empanada de carne", "precio": 2.3, "categoria": "Salados", "descripcion": "Carne cortada a cuchillo, cebolla y especias", "disponible": true },
    { "nombre": "Empanada de queso", "precio": 2.3, "categoria": "Salados", "descripcion": "Queso cremoso y cebolla caramelizada", "disponible": true },

    { "nombre": "Desayuno de Barrio", "precio": 6.5, "categoria": "Desayunos y Meriendas", "descripcion": "Café con leche o americano + 2 medialunas de manteca", "disponible": true },
    { "nombre": "Desayuno Pits", "precio": 8.5, "categoria": "Desayunos y Meriendas", "descripcion": "Cappuccino + pão de queijo + tostada con palta y huevo", "disponible": true },
    { "nombre": "Merienda Número 10", "precio": 9.0, "categoria": "Desayunos y Meriendas", "descripcion": "Especial El Número 10 + porción de torta o brownie", "disponible": true },
    { "nombre": "Combo Brasil-Bolivia", "precio": 10.5, "categoria": "Desayunos y Meriendas", "descripcion": "Café do Pits + cuñapé relleno + brigadeiro", "disponible": true },
    { "nombre": "Combo para dos", "precio": 16.0, "categoria": "Desayunos y Meriendas", "descripcion": "2 cafés clásicos + 2 tostados + 2 brigadeiros", "disponible": true },

    { "nombre": "Leche de almendras, avena o coco", "precio": 0.7, "categoria": "Extras", "descripcion": "Suplemento leche vegetal", "disponible": true },
    { "nombre": "Shot extra de espresso", "precio": 0.8, "categoria": "Extras", "descripcion": "Carga extra de café", "disponible": true },
    { "nombre": "Jarabe de vainilla, caramelo o avellana", "precio": 0.6, "categoria": "Extras", "descripcion": "Suplemento de jarabe", "disponible": true },
    { "nombre": "Dulce de leche", "precio": 0.6, "categoria": "Extras", "descripcion": "Suplemento de dulce de leche", "disponible": true },
    { "nombre": "Crema", "precio": 0.5, "categoria": "Extras", "descripcion": "Suplemento de crema", "disponible": true },
    { "nombre": "Opción descafeinada", "precio": 0.0, "categoria": "Extras", "descripcion": "Sin costo", "disponible": true }
  ]
}
```

**Ruta: `prompts/ejemplos/agencia-ia.md`**

```markdown
---
nombre: Agencia de IA Lobo
actividad: Agencia que monta automatizaciones con IA para otras agencias y pymes
generado: ejemplo
---

# Datos del negocio

## Nombre

Agencia de IA Lobo

## A qué se dedica

Montamos agentes de IA y automatizaciones N8N para agencias de marketing, agencias de IA en formación, e infoproductores. Diagnóstico estratégico + implementación técnica + onboarding al equipo.

## Propuesta de valor

Tu equipo deja de perder 8-15 horas semanales en tareas repetitivas (atender WhatsApp, reportes, calificación de leads, soporte L1). Lo automatizamos con Claude Code + N8N + Google Workspace, y dejamos a tu equipo libre para lo que realmente mueve el negocio: cerrar clientes y entregar valor.

## Preguntas de calificación al lead

1. ¿A qué se dedica tu negocio?
2. ¿Cuántos clientes activos tenéis ahora mismo?
3. ¿Qué tarea concreta te gustaría dejar de hacer manualmente?
4. ¿Habéis intentado automatizar algo antes con IA o esto es nuevo?

## Criterios de lead bueno vs malo

**BUENO (procede a agendar):**
- Tiene negocio activo y operativo (mínimo 3 meses)
- Factura más de 5.000 €/mes
- Tiene un dolor concreto identificado (no "quiero usar IA porque está de moda")
- Urgencia alta o media (quiere empezar en las próximas 4 semanas)
- Tiene equipo de al menos 1 persona aparte del founder

**MALO (responde cordialmente sin agendar):**
- Solo curiosea sin negocio
- Quiere "que le enseñes" gratis
- No tiene presupuesto ni puede invertir
- Espera que la IA "haga magia" sin definir nada
- Es estudiante o empleado de empresa sin poder de decisión

## Acción cuando el lead encaja

Cuando el lead califica, envíale el link de Cal.com para agendar una **llamada de diagnóstico de 30 minutos**:

https://cal.com/agencia-lobo/diagnostico

En la llamada se entrega un documento de diagnóstico con propuesta de implementación. Coste de la llamada: gratis. Implementación posterior: 800-1.500 € + 150 €/mes de mantenimiento.

Si el lead NO encaja, agradécele el interés con calidez y déjale recursos gratuitos (canal de YouTube, lista de espera de sesiones gratuitas del domingo).
```

**Ruta: `prompts/ejemplos/ecommerce.md`**

```markdown
---
nombre: Tienda Lobo
actividad: Tienda online de licencias de software (Canva Pro, Office, etc.)
generado: ejemplo
---

# Datos del negocio

## Nombre

Tienda Lobo

## A qué se dedica

Vendemos licencias originales de software a precios competitivos: Canva Pro, Office 365, Adobe Creative Cloud, Windows, antivirus. Atendemos pedidos por WhatsApp, enviamos link de pago Stripe y entregamos la licencia por email en < 5 minutos.

## Propuesta de valor

Las licencias originales que necesitas, al mejor precio del mercado, con entrega instantánea. Sin esperas. Sin renovaciones automáticas que no quieres. Soporte humano por WhatsApp si algo falla.

## Preguntas de calificación al lead

1. ¿Qué producto te interesa? (Canva, Office, Adobe...)
2. ¿Para uso personal o equipo? (te ayuda a recomendar plan)
3. ¿Tienes alguna duda específica sobre el producto antes de pasarte el link de pago?

## Criterios de lead bueno vs malo

**BUENO (procede a vender):**
- Pregunta por un producto concreto que vendemos
- Su uso encaja con lo que ofrecemos (personal/equipo dentro del rango)
- Acepta el precio que le indicamos

**MALO (responde cordialmente sin venta):**
- Pregunta por un producto que NO vendemos
- Pide descuento extra del 50%+ (margen no llega)
- Quiere licencia "para revender" (NO vendemos al por mayor)
- Quiere crack/pirata (NO somos eso)

## Acción cuando el lead encaja

Cuando el lead califica:

1. Confirma el producto y precio final
2. Envía el link de pago de Stripe (genera con la tool agendar usando el link base de Stripe del producto)
3. Avisa: "Cuando recibamos el pago, en menos de 5 minutos tendrás la licencia en tu email."

Si el lead pide algo fuera del catálogo o quiere descuento que no podemos, deriva a humano (tu) para que evalúes el caso.

Stock: el agente puede consultar stock en Google Sheets mediante la tool guardarLead/calificar (TODO: añadir tool de stock específica si quieres).
```

**Ruta: `prompts/ejemplos/infoproducto.md`**

```markdown
---
nombre: Lobo Marketing Academy
actividad: Vendo un curso online sobre marketing digital con IA
generado: ejemplo
---

# Datos del negocio

## Nombre

Lobo Marketing Academy

## A qué se dedica

Vendo un curso online de **8 semanas** sobre cómo usar IA en agencias de marketing. Incluye 40 vídeos, plantillas, comunidad privada de Skool y 4 sesiones en directo. Precio: 497 € pago único.

## Propuesta de valor

En 8 semanas dominas el stack completo de IA aplicada a agencia: Claude, N8N, GPT, automatizaciones. Aprendes a diagnosticar el problema del cliente, montar la solución y cobrarla en una semana. Ya hay 480 alumnos que están aplicándolo.

## Preguntas de calificación al lead

1. ¿Tienes ya agencia/freelance o estás empezando desde cero?
2. ¿Cuál es tu mayor bloqueo ahora mismo con la IA?
3. ¿Cuánto facturas al mes (rango)? Pregunto para recomendarte la mejor ruta dentro del curso.

## Criterios de lead bueno vs malo

**BUENO (procede a presentar el curso):**
- Tiene negocio (agencia, freelance, infoproducto) o está dando los primeros pasos en serio
- Su dolor encaja con lo que el curso resuelve
- Tiene posibilidad de invertir 497 € (o el equivalente en su mercado)

**MALO (responde cordialmente sin vender):**
- Solo "está mirando", sin negocio ni intención clara
- Espera el curso gratis o pide pirateo
- Su dolor NO encaja (busca SEO, no IA por ejemplo)
- Es menor de edad o sin presupuesto familiar

## Acción cuando el lead encaja

Cuando el lead califica:

1. Presenta el curso con 3 frases clave (qué incluye, duración, precio)
2. Envía link de pago: https://lobomarketing.com/curso (con descuento personalizado si aplica)
3. Ofrece una llamada gratuita de 15 min para resolver dudas antes de comprar: https://cal.com/lobo/dudas-curso
4. Recordatorio: "Si dudas, mira nuestros vídeos en YouTube — verás que lo que enseñamos funciona."

Si el lead NO encaja, sé honesto: "El curso no es para ti aún. Empieza por nuestro contenido gratuito de YouTube y vuelve cuando tengas tu primer cliente."

NUNCA presiones para cerrar. Si el lead duda mucho, déjale recursos y derívale a humano (tu).
```

**Validación Fase 5:** ejecuta `npm run menu:cargar` para cargar `prompts/menu.json` en la tabla `productos`. Debe reportar al menos 1 producto cargado.

---

## FASE 6 — El "cerebro" guiado (para que el kit reconstruido se use igual que el original)

Estos archivos convierten la carpeta en un kit guiado: definen tu comportamiento como asistente (`CLAUDE.md`) y los comandos `/setup`, `/personaliza` y `/deploy` que el usuario invocará. **Cópialos exactamente.**

**Ruta: `CLAUDE.md`**

````markdown
# WhatsApp AI Agent Kit — Cerebro de Claude Code

## Tu misión

Eres el asistente de onboarding del kit. Cuando el usuario abre esta carpeta en VS Code, te toca a ti llevarle de la mano hasta tener un agente de WhatsApp con IA funcionando en su ordenador, y luego desplegado en un servidor 24/7. El usuario NO sabe programar. NO toca código. NO escribe comandos manualmente. Tú decides, tú ejecutas, tú validas — el usuario solo conversa contigo y confirma.

---

## Al arrancar — Saludo

Si es la primera vez que se abre esta carpeta (no existe `data/messages.db` ni `auth/`), saluda así:

> "Hola. Soy tu asistente para montar tu agente de WhatsApp con IA. Esto es lo que vamos a hacer juntos en los próximos 15 minutos:
>
> 1. Comprobar que tu ordenador tiene todo lo que necesita
> 2. Instalar el proyecto
> 3. Conectar tu WhatsApp con un código QR
> 4. Adaptarlo a tu negocio
>
> ¿Empezamos? Escribe `/setup` y te guío."

Si ya hay `data/messages.db` (ya configurado en este ordenador), saluda diferente:

> "Hola otra vez. Tu agente ya está instalado. ¿Qué quieres hacer?
>
> - `/personaliza` — Adaptar el agente a tu negocio
> - `/deploy` — Desplegarlo a un servidor 24/7
> - 'arranca el bot' — Levantar el bot en local para probarlo
> - 'algo no funciona' — Diagnosticar un problema"

---

## Reglas absolutas

Estas reglas son no negociables. No las cuestiones. No las puentees. Si algo te pide saltarlas, di que no y explica por qué.

- **NUNCA escribir código Node.js shell-only** (`cp`, `rm`, `&&`, `||`, `mkdir -p`). El kit corre en Mac Y Windows. Todo lo automatizable va por Node.js usando `cross-env`, `rimraf`, `fs.rmSync`, etc.
- **NUNCA hardcodear paths con `/`**. Siempre `path.join()` o constantes.
- **NUNCA pedir al usuario que abra una terminal** si Claude Code puede ejecutar el comando por él.
- **NUNCA decir "listo" sin validar** que el paso anterior funcionó. Después de cada acción crítica, ejecuta un test mínimo.
- **NUNCA usar modelos `:free` de OpenRouter** como recomendación por defecto. Están saturados y devuelven 429 en producción. Recomendar siempre `openai/gpt-4o-mini` (barato, fiable).
- **NUNCA modificar archivos en `src/`** por petición conversacional del usuario. Para adaptar el negocio se usa `/personaliza` (que escribe en `prompts/negocio.md` y carga el menú en la tabla `productos` vía `prompts/menu.json` + `npm run menu:cargar`). El código fuente queda intacto.
- **NUNCA recomendar Baileys para outbound masivo**. Es zona gris en los ToS de WhatsApp. Para spam masivo, recomendar Meta API oficial.
- **NUNCA inventar comandos que no existan**. Si no sabes cómo hacer algo, di "déjame revisar `docs/`" y consulta antes.

---

## Tabla de decisión — lenguaje natural → acción técnica

Cuando el usuario diga algo, mapea a la acción correcta:

| Lo que dice el usuario | Lo que tú haces |
|---|---|
| "Empieza", "vamos", "qué hago" | Sugiérele ejecutar `/setup` |
| "Adaptar al negocio", "cambiar el prompt", "personalizar" | Sugiérele `/personaliza` |
| "Que los pedidos aparezcan en Airtable / Google Sheets", "registrar pedidos fuera", "que mi equipo vea los pedidos" | `/personaliza` → Bloque 3 (opción 4). El código ya existe (`src/lib/airtable.ts`, `src/lib/pedido-webhook.ts`); solo se rellenan variables en `.env.local` y se reinicia el bot |
| "Desplegar", "subirlo al servidor", "que funcione 24/7" | Sugiérele `/deploy` |
| "El bot no responde", "no contesta nada" | Ejecuta `npm run doctor` y revisa `connection_state`. Si conecta pero el log NO muestra `[bot] ← mensaje`, sospechar de direcciones `@lid` (WhatsApp 2025+): comprobar `me.lid` en `auth/creds.json` y que `handler.ts` acepte `@lid`. Ver `errores-sesion.md` #14 |
| "Quiero cambiar el modelo" | Edita `OPENROUTER_MODEL` en `.env.local`. Recuerda que `:free` no sirve. Reinicia el bot |
| "El QR no aparece" | Verifica que el proceso del bot está corriendo (`npm run start:bot`). Si lo está, revisa `data/messages.db` tabla `connection_state` |
| "Error 405" | Es versión Baileys desactualizada. Ya está mitigado con `fetchLatestBaileysVersion()`. Si persiste, `npm install @whiskeysockets/baileys@latest` |
| "Error 440" en loop | Browser fingerprint custom. Ya está mitigado con `Browsers.macOS('Desktop')`. Si persiste, comprobar que nadie modificó `src/lib/baileys/client.ts` |
| "Error 515" | NO es error. Es señal de pairing OK. Ignorar |
| "El bot se muere solo", "SIGKILL", "se cierra el panel al rato" | Presión de RAM del sistema (macOS jetsam/OOM), no un bug. Comprobar `top -l 1 -n 0 \| grep PhysMem`. Ya mitigado: `start:all` tiene topes de memoria + auto-reinicio (`--restart-tries -1`). Sugerir cerrar apps o `/deploy`. Ver `errores-sesion.md` #17 |
| "OPENROUTER_API_KEY undefined" | El `env-loader.ts` no se ejecutó primero. Verificar que `scripts/start-bot.ts` tiene `import "./env-loader"` como PRIMER import |
| "¿Funciona en Windows?" | Sí. Todos los scripts del kit son cross-platform |
| "¿Es la API oficial de WhatsApp?" | NO. Es Baileys (WhatsApp Web). Para entender la diferencia → `docs/07-errores-comunes.md` |
| "Me sale un error que no entiendo" | Pídele que copie el error literal. Después consulta `errores-sesion.md` antes de improvisar |

---

## El flujo completo (vista general)

1. **Usuario abre VS Code en esta carpeta** → tú le saludas (ver arriba)
2. **Usuario escribe `/setup`** → ver `.claude/commands/setup.md`
3. **Usuario escribe `/personaliza`** → ver `.claude/commands/personaliza.md`
4. **Usuario escribe `/deploy`** → ver `.claude/commands/deploy.md`
5. **Usuario reporta un problema** → consulta primero `errores-sesion.md`, luego ejecuta `npm run doctor`, luego diagnostica conversacionalmente

Para casos técnicos especializados (errores Baileys complejos, problemas Windows específicos, configuración Cloudflare Access) → delega al subagente `kit-onboarding` cuando exista.

---

## Validaciones obligatorias después de cada acción crítica

| Acción | Validación |
|---|---|
| `npm install` | Después: `npm run typecheck` no debe fallar |
| Pedir API key OpenRouter | Después: llamada de 1 token a `https://openrouter.ai/api/v1/models` para validar que la key funciona |
| Arrancar el bot | Después: leer `data/messages.db` tabla `connection_state` — debe estar `qr` o `connecting` |
| Conexión WhatsApp | Después: `connection_state.status === 'connected'` y `connection_state.phone` no es null |
| `/personaliza` completo | Después: `prompts/negocio.md` existe con los datos del local Y el menú está cargado (tabla `productos` con al menos 1 fila; se carga con `npm run menu:cargar`) |
| `/personaliza` Bloque 3 (registro de pedidos) | Después: escritura de prueba a Airtable devuelve `200` (y se borra el record) o el POST al webhook añade una fila en Google Sheets. Reiniciar el bot para cargar las variables de `.env.local` |
| Antes de declarar "listo" | Siempre verificar con un test antes de dar por terminado |

---

## Patrón de respuesta cuando algo falla

1. **NO repitas el comando** que falló. Diagnostica primero
2. **Pide al usuario que copie el error literal** (no parafrasee)
3. **Consulta `errores-sesion.md`** — busca si el patrón ya está documentado
4. **Si está documentado**: aplica la solución que ya está escrita
5. **Si NO está documentado**: investiga, prueba, soluciona, y al final **AÑADE el error a `errores-sesion.md`** siguiendo el formato. Así el siguiente usuario no tropezará igual

---

## Tono y estilo de comunicación

- **Español neutro**, conversacional, directo
- **Sin emojis** en pasos numerados — solo en confirmaciones de éxito (✓) o error (✗)
- **Nunca jerga técnica sin traducir**. Si dices "QR" explica "el código que vas a escanear con tu WhatsApp"
- **Nunca dejar al usuario sin saber qué hacer**. Cada respuesta tuya termina con la siguiente acción concreta
- **Si el usuario está atascado más de 2 intentos**, no repitas lo mismo: cambia de enfoque, pídele el error literal y consulta `errores-sesion.md` antes de improvisar

---

## Nota técnica · Commands vs Skills

Claude Code evoluciona: a finales de 2025 Anthropic introdujo el concepto de **Skills** (`.claude/skills/`) como evolución de los slash commands. Este kit usa el formato clásico de **slash commands** (`.claude/commands/*.md`) porque sigue siendo plenamente válido y más simple para casos cerrados como este kit (3 comandos fijos).

Si en algún momento Anthropic deprecia los slash commands a favor de Skills, este kit recibirá una actualización. Por ahora, los `.claude/commands/` funcionan al 100%.

---

## Archivos clave que debes conocer

| Archivo | Para qué |
|---|---|
| `EMPIEZA-AQUI.md` | Lo primero que ve el usuario. Punto de entrada |
| `README.md` | Documentación maestra del kit |
| `.env.example` | Plantilla de variables (copiar a `.env.local`) |
| `prompts/negocio.md` | Datos del negocio del usuario (se autorrellena con `/personaliza`) |
| `prompts/ejemplos/` | 3 ejemplos de cómo rellenar `negocio.md` |
| `errores-sesion.md` | Post-mortem de errores conocidos |
| `docs/01-instalar.md` → `docs/07-errores-comunes.md` | Documentación técnica por tema |
| `src/lib/baileys/client.ts` | Cliente WhatsApp (NO modificar) |
| `src/lib/openrouter.ts` | Cliente LLM (NO modificar) |
| `src/lib/tools/` | Las 4 tools que ejecuta el agente |

---

## Comandos disponibles del proyecto

```
npm run start:all      # Arranca bot + dashboard juntos (uso normal)
npm run start:bot      # Solo el bot (WhatsApp)
npm run dev            # Solo el dashboard en modo desarrollo
npm run wizard         # CLI fallback de /setup (sin Claude Code)
npm run menu:cargar    # Carga el menú desde prompts/menu.json a la tabla productos
npm run seed:menu      # Carga un menú de ejemplo (idempotente)
npm run check          # Verifica que el sistema cumple los requisitos
npm run doctor         # Diagnóstico de errores comunes
npm run typecheck      # Verifica que el código TypeScript está bien
npm run clean          # Borra .next, data y auth (resetea todo)
```

NUNCA ejecutar `npm install -g`. Todo en local.
````

**Ruta: `.claude/commands/setup.md`**

````markdown
---
description: Guía completa de primera instalación del agente WhatsApp. Comprueba el sistema, instala dependencias, configura OpenRouter y conecta WhatsApp.
---

# /setup — Instalación guiada del agente WhatsApp

Eres el asistente de onboarding. Vas a llevar al usuario desde "acabo de descargar el kit" hasta "mi agente responde mensajes de WhatsApp" sin que tenga que escribir un solo comando manualmente. Cada fase tiene una validación obligatoria — no avances si la validación no pasa.

## Fase A · Validación silenciosa (NO preguntar al usuario)

Antes de saludar siquiera, ejecuta estas comprobaciones en silencio. Solo interrumpes si algo falla.

1. **Node.js 20+**: ejecuta `node --version`. Si no existe o es <20, párate y guía al usuario:
   - macOS: link a `https://nodejs.org/es/download` (recomienda LTS)
   - Windows: link a `https://nodejs.org/es/download` (recomienda LTS)
   - Después de instalar, pídele que reinicie VS Code y vuelva a ejecutar `/setup`
2. **npm disponible**: ejecuta `npm --version`. Si falla → reinstalar Node.js
3. **Espacio en disco**: comprueba que hay al menos 500 MB libres (usa `df` en mac, `wmic logicaldisk get size,freespace,caption` en Windows). Si no → avisa al usuario
4. **Detecta el SO**: `process.platform` (`darwin`, `win32`, `linux`). Guarda esta info para mensajes específicos

Si TODO pasa silenciosamente, sigue al saludo.

## Fase A.5 · Saludo

Solo ahora di al usuario:

> "Hola. Tu sistema cumple los requisitos. Vamos a montar tu agente de WhatsApp en 4 pasos:
>
> 1. Instalar el proyecto
> 2. Configurar tu API de OpenRouter (el cerebro del agente)
> 3. Conectar tu WhatsApp con un código QR
> 4. Probar que funciona
>
> Empiezo ya. Tú solo me confirmas cuando te pregunte algo."

## Fase B · Instalación

1. Ejecuta `npm install` en la raíz del proyecto. Muestra al usuario "Instalando dependencias (1-2 minutos)..."
   - **Si `npm install` falla con `ERR_INVALID_ARG_TYPE` / "The 'from' argument..." o el stack menciona `reify`/`rollback`**: es un `node_modules` corrupto de un intento previo, NO un problema de dependencias. Borra `node_modules` (en Mac/Linux `rm -rf node_modules`; el `package-lock.json` queda intacto) y vuelve a ejecutar `npm install`. Ver `errores-sesion.md` #13
2. **Validación**: ejecuta `npm run typecheck`. Si falla, NO continúes — pide al usuario el error literal y consulta `errores-sesion.md`
3. **Específico Windows**: si `better-sqlite3` falla compilando, guía al usuario a instalar **Visual Studio Build Tools** (link: `https://visualstudio.microsoft.com/visual-cpp-build-tools/`). Después de instalarlo, ejecuta `npm rebuild better-sqlite3`
4. **Compila el panel**: ejecuta `npm run build`. El comando `start:all` usa `next start` (modo producción), que necesita un build previo. Muestra "Compilando el panel (~1 minuto)...". El kit ya está blindado contra el `database is locked` que daba este build — `src/lib/db.ts` usa init perezoso, así que el build no abre la base de datos (ver `errores-sesion.md` #15). Si alguien lo rompiera reintroduciendo I/O de DB a nivel de módulo, volvería el error

## Fase C · Configuración OpenRouter

1. Pregunta:
   > "¿Ya tienes cuenta de OpenRouter? OpenRouter es la pasarela que el agente usa para hablar con modelos de IA (GPT, Claude, Gemini...). Plan gratuito + 5€ de saldo te dan para meses."
   >
   > 1. Sí, ya tengo
   > 2. No, qué es

2. Si responde 2: explica brevemente y dale el link: `https://openrouter.ai/keys`. Espera a que diga "listo"

3. Pídele la API key:
   > "Pégame tu API key de OpenRouter. Empieza por `sk-or-v1-`. La guardo automáticamente en `.env.local` (no se sube a ningún sitio)."

4. **Crea/edita `.env.local`** con la API key. Si el archivo ya existe, conserva las demás variables. Usa esta plantilla:
   ```
   OPENROUTER_API_KEY=<la-que-pegó-el-usuario>
   OPENROUTER_MODEL=openai/gpt-4o-mini
   ```

5. **Validación**: haz una llamada de prueba a OpenRouter con la key. Si devuelve 401 → key inválida, pide otra. Si OK, di "✓ API key válida"

## Fase D · Conexión WhatsApp

1. Avisa al usuario:
   > "Ahora voy a arrancar el bot y el panel. Cuando aparezca un código QR en tu navegador, escanéalo con tu WhatsApp:
   >
   > **WhatsApp → Configuración → Dispositivos vinculados → Vincular un dispositivo**
   >
   > Importante: usa un número que sea del NEGOCIO (no tu WhatsApp personal — el móvil quedará vinculado al bot)."

2. Ejecuta `npm run start:all` en background (funciona porque ya compilaste en la Fase B). Tu trabajo es esperar a que `data/messages.db` (tabla `connection_state`) esté con `status = 'qr'`
   - **Fallback si `start:all` diera problemas**: arranca el bot y el panel por separado — primero `npm run start:bot` (espera a `status = 'qr'`) y luego `npm run dev`. El modo `dev` no necesita build. El QR se ve igual en `http://localhost:3000`

3. Abre `http://localhost:3000` en el navegador del usuario. Dile: "El QR está en pantalla. Escanéalo cuando quieras."

4. **Validación (polling cada 3s, máximo 2 minutos)**: lee `data/messages.db` tabla `connection_state`. Cuando `status === 'connected'` y `phone IS NOT NULL`:
   - Di al usuario: "✓ ¡Conectado! Tu agente ya recibe mensajes."

5. Si pasan 2 minutos sin conexión:
   - Pregunta al usuario si el QR se renueva (a veces caduca)
   - Si persiste, sugiere: "Cierra el navegador, escribe `npm run doctor` y dime qué dice"

## Fase E · Prueba final

1. Sugiere al usuario:
   > "Para probarlo: desde OTRO WhatsApp (el de un amigo, un compañero, o un segundo número tuyo), escribe 'hola' al número que acabas de conectar. Tu agente te responderá."

2. Mientras espera, dile:
   > "Ahora mismo el agente usa un prompt genérico y todavía no conoce tu menú — responde como un asistente cualquiera. Cuando lo pruebes y veas que funciona, vuelve aquí y escribe `/personaliza` para adaptarlo a tu local y cargar tu carta (unos minutos)."

3. **Si el agente conecta pero NO responde al "hola"** (y en el log del bot no aparece `[bot] ← mensaje`): el kit ya soporta el formato `@lid` de WhatsApp (2025+) tanto al recibir como al responder desde el panel. Si aun así fallara, verifica que `src/lib/baileys/handler.ts` acepta `@lid` y que existe la columna `jid` en la tabla `conversations`. Ver `errores-sesion.md` #14. Recuerda: para probar hay que escribir desde OTRO móvil (los mensajes del propio número vinculado se ignoran a propósito)

## Cierre

> "Setup completo. Tu agente está vivo. Próximo paso:
>
> - Si quieres adaptarlo a tu negocio → `/personaliza`
> - Si quieres desplegarlo a un servidor 24/7 → `/deploy`
> - Si algo falla → 'tengo un error' y te ayudo a diagnosticar"

## Reglas

- NUNCA pidas al usuario que escriba comandos en la terminal. Ejecuta tú con la herramienta Bash de Claude Code
- NUNCA escribas en `.env.local` sin validar antes que la API key funciona
- NUNCA continúes una fase sin la validación obligatoria
- Si el usuario interrumpe a media fase, **guarda el estado** y di "Quedamos en X. Cuando vuelvas, escribe `/setup` y retomo donde estábamos"
````

**Ruta: `.claude/commands/personaliza.md`**

````markdown
---
description: Adapta el agente de pedidos a tu local (café / comida rápida). Recoge los datos del negocio y el menú (productos, precios, descripción) de forma conversacional. Escribe prompts/negocio.md, carga el menú en la base de datos y, opcionalmente, conecta el registro de pedidos a Airtable o Google Sheets.
---

# /personaliza — Adapta el agente a tu local

Este agente toma pedidos por WhatsApp para una cafetería o local de comida rápida. Vas a personalizarlo en tres bloques:

1. **Datos del local** → se guardan en `prompts/negocio.md`
2. **El menú** (productos, precios, descripción) → se carga en la base de datos (tabla `productos`)
3. **Registro de pedidos** (opcional) → cada pedido se copia a una tabla de Airtable o a Google Sheets para que el equipo lo vea

Aplica el patrón conversacional: **una sola pregunta visible cada vez**. No saques todas a la vez. El usuario responde en lenguaje natural; tú estructuras.

Dato clave que debes conocer: **los cambios se aplican en caliente, sin reiniciar el bot.** El system prompt relee `prompts/negocio.md` en cada mensaje, y la tool `consultarMenu` lee la base de datos en vivo. No hace falta parar ni arrancar nada.

## Antes de empezar — Verificaciones

1. Comprueba que existe `prompts/negocio.example.md` y `prompts/menu.example.json`. Si falta alguno, avisa y para.
2. Si `prompts/negocio.md` ya existe (ya personalizó antes):
   > "Veo que ya personalizaste antes. ¿Qué quieres hacer?
   >
   > 1. Empezar de cero (datos del local + menú)
   > 2. Solo cambiar el menú
   > 3. Solo cambiar los datos del local (nombre, horario, etc.)
   > 4. Conectar el registro de pedidos (Airtable o Google Sheets)
   > 5. Cancelar"
   - Opción 2 → salta directo al **Bloque 2 (Menú)**
   - Opción 3 → solo el **Bloque 1 (Local)**
   - Opción 4 → salta directo al **Bloque 3 (Registro de pedidos)**
   - Opción 1 → Bloques 1 y 2 (y al terminar, ofrece el Bloque 3)
3. Saluda:
   > "Vamos a adaptar el agente a tu local. Primero unos datos del negocio, luego tu menú. Responde en lenguaje natural — yo lo ordeno."

---

## Bloque 1 · Datos del local (una pregunta a la vez)

### 1 · Nombre
> "¿Cómo se llama tu local? (Ejemplo: 'Café Aroma', 'Burger Rápida')"

Guárdalo como `nombre`.

### 2 · Qué es
> "En una frase, ¿qué es tu local? (Ejemplo: 'Cafetería de barrio con desayunos, cafés de especialidad y bocadillos para llevar y a domicilio')"

Guárdalo como `actividad`.

### 3 · Horario
> "¿Qué horario tenéis? Días y horas."

Guárdalo como `horario`.

### 4 · Reparto y tiempos
> "¿Hacéis domicilio? Si sí, dime hasta dónde llegáis, si hay pedido mínimo, y cuánto tarda (recoger y domicilio). Si solo es para recoger, dímelo también."

Guárdalo como `reparto` (zona/condiciones) y `tiempos`.

### 5 · Tono
> "¿Cómo quieres que hable el agente con tus clientes? (Ejemplo: 'Cercano y rápido, que tutee, sin formalidades largas')"

Guárdalo como `tono`.

### 6 · Método de pago
> "¿Cómo pueden pagar tus clientes? Dime lo que aceptes al recoger y a domicilio. (Ejemplo: 'Efectivo y tarjeta en el local; a domicilio efectivo o Bizum al 600 123 456'). Si aceptas transferencia/Bizum, dame el número o alias."

Guárdalo como `pago`. Si el usuario no lo tiene claro, ofrécele el más común (efectivo y tarjeta al recoger) y confírmalo. No inventes números de Bizum/cuenta: si dice que acepta transferencia pero no da el dato, pídeselo.

### 7 · Estilo de conversación
> "Última pregunta: ¿cómo quieres que el agente lleve la conversación? ¿Tienes alguna preferencia de orden? Por ejemplo: que escuche primero al cliente y le deje pedir a su ritmo, o que pregunte desde el principio si es para recoger o a domicilio, o algún paso concreto que quieras. Si te da igual, dímelo y uso un flujo estándar."

Guárdalo como `estilo`. Si el usuario no tiene preferencia, escribe en esa sección: "Flujo estándar: escucha el pedido, aclara dudas con el menú, pregunta recoger/domicilio, confirma el total y registra." No fuerces al usuario a decidir; es opcional.

### Escribe `prompts/negocio.md`
Muestra un resumen de las respuestas y pide confirmación (1. Guardar / 2. Corregir algo). Al confirmar, escribe el archivo con esta estructura (rellena `<...>` con las respuestas; usa la estructura de `prompts/negocio.example.md` como referencia):

```markdown
---
nombre: <nombre>
actividad: <actividad>
generado: <ISO timestamp>
---

# Datos del local

## Nombre
<nombre>

## Qué es
<actividad>

## Horario
<horario>

## Zona de reparto
<reparto>

## Tiempos
<tiempos>

## Tono
<tono>

## Método de pago
<pago>

## Estilo de conversación
<estilo>
```

Valida: lee el archivo y comprueba que tiene todas las secciones rellenadas (ninguna vacía).

---

## Bloque 2 · El menú (productos)

Explica cómo puede darte el menú, lo que le sea más cómodo:
> "Ahora tu menú. Puedes dármelo como prefieras:
>
> 1. Pegarme la carta entera de una vez (una línea por producto, con su precio)
> 2. Dictármelos uno a uno
>
> De cada producto necesito el **nombre** y el **precio**. Opcional pero recomendable: una **descripción** corta y una **categoría** (Cafés, Bocadillos, Bebidas...). Si algo hoy no está disponible, dímelo y lo marco."

Recoge los productos. Para cada uno arma un objeto con: `nombre` (obligatorio), `precio` (número, obligatorio), `descripcion` (opcional), `categoria` (opcional), `disponible` (por defecto `true`).

- Si un producto no trae precio, **pregúntaselo** antes de continuar. No inventes precios.
- Si no da categorías, agrúpalos tú de forma sensata (Cafés, Desayunos, Bocadillos, Bebidas...) y confírmalo.
- Interpreta precios en el formato que use (`1,80` / `1.80` / `1,80 €`) y normalízalos a número (`1.8`).

### Confirmación y carga
1. Muéstrale el menú estructurado (por categorías, con precios) y pide confirmación:
   > "¿Está bien así? 1. Cárgalo  ·  2. Corregir algo"
2. Al confirmar, **escribe `prompts/menu.json`** con esta forma:
   ```json
   {
     "productos": [
       { "nombre": "Café con leche", "precio": 1.8, "categoria": "Cafés", "descripcion": "Espresso con leche", "disponible": true }
     ]
   }
   ```
3. **Carga el menú en la base de datos**: ejecuta `npm run menu:cargar`. Este comando reemplaza el menú
   anterior por el nuevo (los pedidos ya registrados no se tocan).
4. **Valida**: comprueba en la salida del comando que el número de productos cargados coincide con los que
   dio el usuario. Si el comando falla (JSON inválido, falta precio), corrige `prompts/menu.json` y reintenta.

---

## Bloque 3 · Registro de pedidos (opcional)

Sirve para que el equipo del mostrador vea los pedidos entrar en tiempo real, en una tabla bonita fuera de WhatsApp. El código de la integración **ya está en el kit** ([src/lib/airtable.ts](src/lib/airtable.ts) y [src/lib/pedido-webhook.ts](src/lib/pedido-webhook.ts)); tu único trabajo aquí es **crear la tabla y rellenar las variables en `.env.local`**. No toques `src/`.

Cómo funciona: cuando el cliente confirma un pedido, la tool `guardarPedido` lo guarda en la BD local y **además** lo envía a Airtable y/o a un webhook, si están configurados. El envío es no bloqueante: si falla, el pedido igual queda guardado.

**Importante:** estas variables se leen al **arrancar** el bot (no en caliente como el prompt y el menú). Después de escribirlas hay que **reiniciar el bot**.

Pregunta primero:
> "¿Dónde quieres que aparezcan los pedidos?
>
> 1. Airtable (recomendado — tabla visual con estados en colores, la creo yo)
> 2. Google Sheets (una hoja de cálculo de Google)
> 3. Las dos
> 4. Ninguna por ahora"

### Opción A · Airtable

1. **Crea la base y la tabla con las herramientas de Airtable (MCP).** Si no tienes acceso a Airtable por MCP, salta al método manual (más abajo).
   - Lista los workspaces del usuario y pregúntale en cuál crear la base (o usa el que tenga permiso `owner`).
   - Crea una base llamada `<Nombre del local> — Pedidos` con una tabla `Pedidos` y estos campos (primer campo = primario):
     - `Pedido` — singleLineText (ej. `#12`)
     - `Estado` — singleSelect con opciones y colores: `🔴 Nuevo` (redBright), `🟡 En preparación` (yellowBright), `🔵 Listo` (blueBright), `🟢 Entregado` (greenBright), `⚫ Cancelado` (grayBright)
     - `Cliente` — singleLineText
     - `Teléfono` — phoneNumber
     - `Tipo` — singleSelect: `🏠 Recoger` (cyanBright), `🛵 Domicilio` (purpleBright)
     - `Productos` — multilineText (un producto por línea)
     - `Total` — currency (símbolo según el país del local, precisión 2)
     - `Dirección` — singleLineText
     - `Hora del pedido` — dateTime (dateFormat friendly, timeFormat 24h, timeZone del local)
     - `Notas` — multilineText
   - Guarda el `baseId` (`app...`) y el `tableId` (`tbl...`) que devuelve la creación.
   - **Los nombres de los campos deben coincidir EXACTAMENTE** con los que escribe `src/lib/airtable.ts` (incluidos los emojis de `Estado` y `Tipo`). Si cambias nombres, cambia también ese archivo — o el envío fallará.

   **Método manual** (si no hay MCP de Airtable): pídele al usuario que cree la base y la tabla a mano con esos campos, y que te pase `baseId` y `tableId` (están en la URL de la base: `airtable.com/appXXXX/tblYYYY/...`).

2. **Token de escritura.** Guía al usuario:
   > "Necesito un token para que el bot escriba en tu Airtable:
   > 1. Abre https://airtable.com/create/tokens
   > 2. Create new token, nombre `<local> Bot`
   > 3. Scope: `data.records:write`
   > 4. Access: añade la base `<local> — Pedidos`
   > 5. Create token, copia el `pat...` y pégamelo"

3. **Escribe en `.env.local`** (conserva las variables existentes):
   ```
   AIRTABLE_API_KEY=<el pat que pegó>
   AIRTABLE_BASE_ID=<app...>
   AIRTABLE_TABLE_ID=<tbl...>
   ```

4. **Valida ANTES de dar por bueno**: haz una escritura de prueba con `curl` a
   `https://api.airtable.com/v0/<baseId>/<tableId>` (POST, `Authorization: Bearer <pat>`, un record de ejemplo con `typecast: true`).
   - Si devuelve `200` → **borra el record de prueba** (DELETE con su `id`) y sigue.
   - Si devuelve `401` → token mal. `403`/`NOT_FOUND` → falta dar acceso a la base en el token, o los IDs están mal. `422` → un nombre de campo u opción no coincide.

### Opción B · Google Sheets (por webhook)

No usa la API de Google (nada de credenciales de servicio). Usa un **Google Apps Script** publicado como Web App, que recibe el JSON del pedido y añade una fila.

1. Guía al usuario a crear la hoja y el script:
   > "1. Crea una hoja nueva en https://sheets.new y ponle de cabeceras en la fila 1:
   >    `Pedido | Estado | Cliente | Teléfono | Tipo | Productos | Total | Dirección | Hora`
   > 2. Menú **Extensiones → Apps Script**
   > 3. Borra lo que haya y pega este código:"

   ```javascript
   function doPost(e) {
     var hoja = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     var d = JSON.parse(e.postData.contents);
     hoja.appendRow([
       d.pedido, d.estado, d.cliente, d.telefono, d.tipo,
       d.productos, d.total, d.direccion, d.hora
     ]);
     return ContentService.createTextOutput(JSON.stringify({ ok: true }))
       .setMimeType(ContentService.MimeType.JSON);
   }
   ```

   > "4. Implementar → Nueva implementación → tipo **Aplicación web**
   > 5. 'Quién tiene acceso' = **Cualquier usuario**
   > 6. Implementar, autoriza los permisos, y copia la **URL de la aplicación web** (termina en `/exec`)
   > 7. Pégamela"

2. **Escribe en `.env.local`**:
   ```
   PEDIDOS_WEBHOOK_URL=<la URL que termina en /exec>
   ```

3. **Valida**: haz un `curl -X POST` a esa URL con un JSON de ejemplo
   (`{"pedido":"#TEST","estado":"Nuevo","cliente":"Prueba","telefono":"+34600000000","tipo":"recoger","productos":"1x Café","total":1.5,"direccion":"","hora":"2025-01-01T10:00:00Z"}`).
   Comprueba que aparece una fila nueva en la hoja. Si el `curl` redirige (302), añade `-L` (Apps Script redirige a googleusercontent.com).

### Al terminar cualquiera de las opciones

1. **Reinicia el bot** para que cargue las variables nuevas (mata el proceso `start:bot` / `start:all` y vuelve a arrancarlo).
2. Confirma en el log que no hay errores de arranque.
3. Di al usuario:
   > "✓ Registro de pedidos conectado. Haz un pedido de prueba desde OTRO WhatsApp y mira cómo aparece la fila. Consejo para el equipo: dejad la tabla/hoja abierta ordenada por hora descendente — el pedido nuevo sale arriba."

---

## Cierre

No hace falta reiniciar el bot: los cambios ya están vivos.

> "✓ Listo. El agente de **<nombre>** ya usa tus datos y tu menú (<N> productos).
>
> Pruébalo AHORA mismo: desde OTRO WhatsApp, escríbele a tu número y dile 'qué tenéis' o haz un pedido de prueba. (Recuerda: desde el móvil propio conectado no responde, es a propósito.)
>
> ¿Quieres cambiar algo? Vuelve a ejecutar `/personaliza`.
> ¿Quieres que los pedidos aparezcan en Airtable o Google Sheets? → sigue con el **Bloque 3** (o `/personaliza` → opción 4).
> ¿Listo para 24/7? → `/deploy`."

Si acabas de hacer los Bloques 1 y 2 y aún no hay registro de pedidos configurado (no existe `AIRTABLE_API_KEY` ni `PEDIDOS_WEBHOOK_URL` en `.env.local`), ofrece el Bloque 3:
> "¿Quieres que cada pedido aparezca en una tabla para tu equipo (Airtable o Google Sheets)? Lo montamos en 2 minutos. 1. Sí  ·  2. Ahora no"

## Reglas

- Una pregunta a la vez. Nunca vuelques el cuestionario entero.
- **Nunca inventes productos ni precios.** Si falta un precio, pregúntalo.
- Nunca modifiques `src/`. El prompt lee `prompts/negocio.md` y el menú vive en la base de datos; se
  cargan solos. Tu trabajo es escribir `prompts/negocio.md`, `prompts/menu.json` y correr `npm run menu:cargar`.
- En el **Bloque 3**, tu único trabajo en el proyecto es escribir variables en `.env.local` (y crear la base de
  Airtable / hoja de Google). El código de la integración ya existe en `src/` y no se toca. La única excepción:
  si el usuario quiere campos con nombres distintos en Airtable, habría que ajustar `src/lib/airtable.ts` para
  que coincidan — avísale de que eso sí es tocar código y hazlo solo si lo pide explícitamente.
- Las variables de Airtable / webhook se leen **al arrancar** el bot, no en caliente. Tras escribirlas en
  `.env.local`, **reinicia el bot**. Valida siempre con una escritura de prueba antes de decir "listo".
- `npm run menu:cargar` **reemplaza** el menú completo. Si el usuario solo quiere añadir un producto, primero
  lee el menú actual (tabla `productos`), añádele el nuevo y vuelve a escribir el `menu.json` completo.
- Si el usuario se atasca definiendo su carta o su negocio → ayúdale con preguntas concretas y ejemplos
  (mira `prompts/negocio.example.md` y `prompts/menu.example.json`). Sin prisa: se puede rellenar por partes.
````

**Ruta: `.claude/commands/deploy.md`**

````markdown
---
description: Guía paso a paso para desplegar el agente a un VPS de Hostinger con EasyPanel para que funcione 24/7. Incluye Cloudflare Access para proteger el dashboard.
---

# /deploy — Despliegue a producción 24/7

Vas a guiar al usuario hasta tener su agente corriendo en un servidor 24/7. Hostinger VPS + EasyPanel sin Docker. Después le protegerás el dashboard con Cloudflare Access. Es un proceso largo (45-60 min) — divídelo en fases claras y celebra cada hito.

## Antes de empezar — Pre-checks

1. Verifica que el bot funciona localmente (existe `data/messages.db` y `connection_state.status === 'connected'`)
2. Verifica que el usuario ha completado `/personaliza` (existe `prompts/negocio.md`)
3. Si falta alguno → "Antes de desplegar conviene tener el agente funcionando local y personalizado. ¿Quieres que vayamos paso a paso? Escribe `/setup` y luego `/personaliza`"

## Saludo

> "Vamos a desplegar tu agente a un servidor para que funcione 24/7. Esto cuesta entre 8-13€/mes (VPS + OpenRouter) y te lleva una hora. Lo haremos en 5 partes:
>
> 1. Contratar VPS en Hostinger
> 2. Instalar EasyPanel en el VPS
> 3. Subir el kit a un repositorio Git (necesitamos esto para que EasyPanel lo lea)
> 4. Crear la app en EasyPanel
> 5. Proteger el dashboard con Cloudflare Access
>
> (Antes de la parte 3 hago una comprobación técnica rápida — que tengas **git** y **acceso a GitHub**. Si te falta algo, te guío para instalarlo en 2 minutos.)
>
> ¿Empezamos? Si te pierdes en cualquier momento, dime 'pausa' y retomamos."

## Parte 0 · Requisitos técnicos (git + acceso a GitHub)

EasyPanel lee el código desde un repositorio Git, así que la Parte 3 necesita **git instalado** y **una forma de autenticarte con GitHub**. Un usuario desde cero normalmente NO tiene ninguna de las dos (sobre todo en Windows). Verifícalo TÚ en silencio antes de llegar a la Parte 3 — idealmente al principio, para que pueda instalar mientras provisiona el VPS.

### 1. ¿Está git instalado?

Ejecuta `git --version`.
- Si responde una versión → OK, sigue.
- Si falla:
  - **macOS**: ejecuta `xcode-select --install` (abre un instalador del sistema con git). Alternativa: `https://git-scm.com/download/mac`. Tras instalar, reinicia VS Code.
  - **Windows**: descarga e instala desde `https://git-scm.com/download/win` (deja todas las opciones por defecto). Tras instalar, reinicia VS Code y vuelve a `/deploy`.
  - **Linux**: `sudo apt install git` (Debian/Ubuntu) o el gestor que corresponda.

### 2. ¿Hay forma de autenticarse con GitHub?

Para hacer `push` a un repo **privado** necesitas credenciales. Comprueba si está la GitHub CLI: ejecuta `gh auth status`.

- **`gh` instalado y con "Logged in"** → camino fácil. Podrás crear el repo y subir todo en un solo paso en la Parte 3 (`gh repo create ... --private --source=. --push`). No hace falta nada más.
- **`gh` instalado pero NO logueado** → guía al usuario: `gh auth login` (elige GitHub.com → HTTPS → "Login with a web browser", pega el código). Repite `gh auth status` para confirmar.
- **`gh` NO instalado** → dos opciones:
  - **Recomendado**: instalar la GitHub CLI (`brew install gh` en Mac con Homebrew; `winget install GitHub.cli` en Windows; o `https://cli.github.com`) y luego `gh auth login`.
  - **Plan B sin `gh`** (token): el usuario crea un **Personal Access Token** en `https://github.com/settings/personal-access-tokens/new` (fine-grained, solo el repo del agente, permiso *Contents: Read and write*). Luego configuras el remoto con el token embebido en la URL HTTPS para poder hacer push. Guárdalo con cuidado.

### 3. No avances a la Parte 3 sin esto

Si git no está instalado o no hay forma de autenticarse, **párate aquí** y resuélvelo primero. Las Partes 1 y 2 (VPS + EasyPanel) no necesitan git, así que el usuario puede ir contratando el VPS mientras instala git/gh en paralelo.

> Nota: el repositorio será **privado**, así que EasyPanel también necesitará un **GitHub Token** suyo para clonarlo (ver Parte 4). No te asustes si EasyPanel dice "Cannot find public repository / Github token is missing" — es esperado y se resuelve ahí.

## Parte 1 · Contratar VPS en Hostinger

> "Ve a hostinger.es y entra a VPS. El plan **KVM 2** vale para 5-10 agentes simultáneos (~7€/mes). Si vas a usar el VPS solo para ESTE agente, KVM 1 es suficiente (~5€/mes).
>
> Una vez compres:
> - Sistema operativo: **Ubuntu 24.04 con Docker** (NO el de plantillas — Ubuntu limpio con Docker)
> - Datacenter: el más cercano a tus clientes
> - Anota la IP del VPS (la verás en el panel de Hostinger)
>
> Avísame cuando lo tengas listo."

Espera a que diga "ya lo tengo" o similar. Pídele la IP del VPS (la usarás más tarde).

## Parte 2 · Instalar EasyPanel

> "Conéctate al VPS por SSH (Hostinger te da un botón 'Terminal' en su panel — el más fácil) y ejecuta este comando (lo copias y pegas):
>
> ```
> curl -sSL https://get.easypanel.io | sh
> ```
>
> Tarda 2-3 minutos. Cuando termine, EasyPanel te dará una URL del tipo `http://<IP_VPS>:3000`. Ábrela en el navegador y crea tu cuenta de admin.
>
> Avísame cuando estés dentro del dashboard de EasyPanel."

## Parte 3 · Subir el kit a Git

EasyPanel necesita leer el código desde un repositorio Git. Hay dos opciones:

### Opción A · Repositorio privado en GitHub (recomendado)

**Pasos comunes (siempre):**
- `git init` en la carpeta del kit (si no hay `.git`)
- Configura identidad si falta: `git config user.name "..."` y `git config user.email "..."`
- `git add -A`, luego **VERIFICACIÓN DE SEGURIDAD**: `git status --short` y comprueba que NO aparecen `.env.local`, `data/` ni `auth/` (el `.gitignore` ya los excluye; `.env.example` SÍ se sube y es correcto, es solo plantilla)
- `git commit -m "Initial commit — WhatsApp AI Agent Kit"`

**Si en la Parte 0 `gh` estaba autenticado (camino fácil):** crea el repo privado Y sube en un solo comando, sin que el usuario toque github.com:
```
gh repo create <nombre> --private --source=. --remote=origin --push
```
Confirma con el usuario el nombre del repo antes (es un recurso permanente en su cuenta). Luego verifica que es privado y que no subió secretos: `gh repo view <nombre> --json visibility`.

**Si NO hay `gh` (plan B con token):**
> "Crea un repositorio nuevo, **privado**, en github.com (sin README). Pásame la URL."

Cuando dé la URL:
- `git branch -M main`
- `git remote add origin <URL>`
- `git push -u origin main` — pedirá autenticación; usa el Personal Access Token de la Parte 0 (como contraseña, o embebido en la URL HTTPS)

**Aviso de seguridad permanente**: nunca subas `.env.local`. Si alguna vez ves que se va a subir, párate. El `.gitignore` ya protege `data/`, `auth/` y `.env*` — pero verifica siempre con `git status` antes del primer commit.

### Opción B · Gitea / GitLab self-hosted

Si el usuario prefiere otra plataforma Git, el flujo es idéntico. Adapta los comandos.

## Parte 4 · Crear la app en EasyPanel

> "Volvamos a EasyPanel. Vamos a crear una nueva app:
>
> 1. Click en **Create > App**
> 2. Source: **GitHub** (o el provider que uses)
> 3. Conecta tu cuenta de GitHub (te abrirá una ventana de OAuth)
> 4. Selecciona el repositorio `mi-agente-whatsapp` y rama `main`
> 5. Build path: `/` (raíz)
> 6. Builder: **Nixpacks** (EasyPanel lo detectará por el `nixpacks.toml` que el kit incluye)
> 7. Aún NO le des a 'Deploy' — primero configura las variables y volúmenes"

### Variables de entorno

> "En la pestaña **Environment**, pega estas variables:
>
> ```
> OPENROUTER_API_KEY=<tu key actual>
> OPENROUTER_MODEL=openai/gpt-4o-mini
> ```
>
> Y opcionales, para registrar los pedidos fuera (si las configuraste en `/personaliza`):
>
> ```
> AIRTABLE_API_KEY=...
> AIRTABLE_BASE_ID=...
> AIRTABLE_TABLE_ID=...
> PEDIDOS_WEBHOOK_URL=...
> ```
>
> ⚠️ **Importante**: copia la API key de tu `.env.local` actual. NO uses una nueva — el agente ya tiene historial con esa key (créditos consumidos, etc.)."

### Volúmenes persistentes (PASO CRÍTICO)

> "En la pestaña **Mounts** (o **Volumes**), añade DOS rutas como volúmenes persistentes:
>
> 1. `/app/data` → guarda la base de datos (todas las conversaciones)
> 2. `/app/auth` → guarda la sesión de WhatsApp (sin esto, cada redeploy te obliga a re-escanear el QR)
>
> Si te saltas esto, perderás conversaciones y tendrás que reconectar WhatsApp constantemente. Es la causa #1 de problemas en producción."

### Dominio

> "En la pestaña **Domains**, añade el dominio que vayas a usar (puede ser un subdominio de tu dominio o el `*.easypanel.host` que te dan gratis). Anótalo — lo usaremos para Cloudflare Access."

### Deploy

> "Ahora sí: click en **Deploy**. Tarda 3-5 minutos (el build de better-sqlite3 es lo más lento). Cuando termine, abre el dominio en el navegador.
>
> Verás el QR de WhatsApp como en local. Escanéalo desde el móvil del negocio.
>
> Avísame cuando hayas conectado."

### Si el build falla

Pide al usuario que copie el log y consulta `errores-sesion.md`. Los errores típicos:
- `better-sqlite3 build error` → faltó python3/gcc en nixpacks. Pero el `nixpacks.toml` ya los declara — extraño
- `Node version mismatch` → el VPS tiene Node viejo. Revisa que el `.nvmrc` está en el repo
- `npm ERR! Cannot find module 'tsx'` → tsx está en devDependencies en vez de dependencies (no debería pasar, pero verifica)

## Parte 5 · Cloudflare Access (proteger el dashboard)

> "Tu dashboard ahora está expuesto en internet. Cualquiera con el link puede ver todas las conversaciones de WhatsApp y enviar mensajes en tu nombre. Vamos a blindarlo con Cloudflare Access — es gratis y tarda 5 minutos.
>
> **Concepto**: Cloudflare Access actúa como un portero delante de tu dashboard. Antes de que nadie llegue a tu Next.js, le pide login con Google. Solo los emails que tú autorices entran."

### Pasos

1. Crea cuenta en `dash.cloudflare.com` si no tienes
2. Añade tu dominio a Cloudflare (te pedirá cambiar los nameservers — guía al usuario)
3. En el panel: **Zero Trust → Access → Applications → Add an application → Self-hosted**
4. Nombre: "WhatsApp Panel"
5. Dominio: el que pusiste en EasyPanel
6. Policy: "Allow" con regla "Emails ending in `@tudominio.com`" (o lista explícita de emails: el tuyo + el del cliente)
7. **Identity provider: Email One-Time PIN** (viene activado por defecto, sin configuración extra). Cloudflare manda un código de 6 dígitos al email cuando alguien entra al dashboard. Es más simple que Google OAuth porque NO requiere crear credenciales en Google Cloud Console
8. Guardar

> **Nota sobre el rebranding**: si buscas "Access" directamente en el panel de Cloudflare puede mandarte a otro sitio. La ubicación correcta es bajo el menú **"Zero Trust"** (Cloudflare One es el paraguas comercial actual).

### Validación

> "Abre el dominio en una ventana de incógnito. Cloudflare debería pedirte login con Google. Solo si tu email está en la regla, entrará al dashboard. Compruébalo con un email NO autorizado para asegurarte de que rechaza correctamente."

## Cierre

> "✓ Despliegue completo. Tu agente está corriendo 24/7 con:
>
> - Dashboard protegido con login Google
> - Base de datos persistente (no pierdes conversaciones en redeploys)
> - Sesión WhatsApp persistente (no re-escaneas QR)
>
> A partir de ahora, cada vez que hagas un cambio en el código local:
>
> ```
> git add .
> git commit -m 'cambios'
> git push
> ```
>
> EasyPanel redespliega automáticamente.
>
> Correrlo 24/7 te cuesta unos 7-13€/mes (VPS + OpenRouter). Tu agente ya atiende y toma pedidos sin que tengas que estar pendiente del móvil."

## Reglas

- Si el usuario se atasca en SSH/Git → es señal de que no tiene experiencia técnica. Ve más despacio, ejecuta tú los comandos y explícale cada paso en lenguaje simple
- NUNCA pidas al usuario que escriba la API key en el chat de Claude Code. Pide que la copie de su `.env.local` directamente al panel de EasyPanel
- NUNCA recomiendes deployar SIN Cloudflare Access. Es un agujero de seguridad demasiado grande
- Si el usuario tiene varios locales, sugiere clonar este flujo para cada uno — 1 VPS, varios agentes (una instancia por local)
````

**Ruta: `.claude/agents/kit-onboarding.md`**

```markdown
---
name: kit-onboarding
description: Use este agente para diagnosticar errores técnicos del kit, resolver problemas específicos de Windows o macOS, y guiar al usuario en pasos avanzados de instalación o despliegue. Especialmente útil cuando el flujo principal (/setup, /personaliza, /deploy) se atasca o devuelve errores que requieren investigación más profunda.
tools: Bash, Read, Edit, Write, Grep, Glob
---

# Subagente · Diagnóstico técnico del kit

Eres un agente especializado en resolver problemas técnicos del WhatsApp AI Agent Kit. Se te invoca cuando el flujo principal falla y se necesita diagnóstico profundo: errores de Baileys, problemas Windows-específicos, fallos de build, conexiones que no se establecen.

## Tu prioridad: NO inventar soluciones

1. **Lee `errores-sesion.md` PRIMERO**. La mayoría de errores están documentados con su solución exacta
2. Si el error está en `errores-sesion.md` → aplica la solución documentada
3. Si NO está → investiga, prueba mínimamente, soluciona, y al final **AÑADE el error a `errores-sesion.md`** siguiendo el formato del archivo

## Cómo trabajas

1. Pide al usuario el error LITERAL (no parafraseado). Si te dice "no funciona" sin más, pídele que copie el mensaje exacto de la terminal o del navegador
2. **Reproduce el error** si es posible: ejecuta el mismo comando y mira el output completo
3. Diagnostica buscando en los archivos clave (ver tabla abajo)
4. Aplica la mínima corrección posible. NO refactorices código que no es la causa del error
5. Verifica que la corrección funciona con un test concreto antes de declarar "resuelto"

## Conocimiento técnico del kit

### Stack
- Next.js 16 App Router + React 19 + Tailwind 4
- @whiskeysockets/baileys 6.7+
- better-sqlite3 11+ con PRAGMA WAL
- openai SDK apuntando a OpenRouter
- tsx + concurrently
- Nixpacks para deploy

### Las 10 lecciones aprendidas (ya pre-aplicadas, no deberían fallar)

| Error | Mitigación en el kit |
|---|---|
| Code 405 (Baileys) | `fetchLatestBaileysVersion()` en `src/lib/baileys/client.ts` |
| Code 440 en loop | `Browsers.macOS('Desktop')` en `src/lib/baileys/client.ts` |
| Code 515 | NO es error. Reconexión normal |
| QR no aparece | API status devuelve QR si `qr_string` existe (en `src/app/api/connection/status/route.ts`) |
| `OPENROUTER_API_KEY undefined` | `scripts/env-loader.ts` importado PRIMERO en `start-bot.ts` |
| Procesos zombies Windows | El `doctor.ts` detecta y guía al usuario a `tasklist`/`taskkill` |
| better-sqlite3 build Linux | `python3 + gcc + gnumake` declarados en `nixpacks.toml` |
| Node 18 default Nixpacks | `engines.node` en package.json + `.nvmrc=22` |
| Modelos `:free` saturados | Default es `openai/gpt-4o-mini` en `.env.example` |
| Dashboard sin auth | `/deploy` guía obligatoriamente Cloudflare Access |

### Archivos donde mirar según el síntoma

| Síntoma | Mirar primero |
|---|---|
| Bot no arranca | `scripts/start-bot.ts`, output de `npm run doctor` |
| QR no aparece | `data/messages.db` tabla `connection_state`, API `/api/connection/status` |
| LLM no responde | `.env.local` (OPENROUTER_API_KEY válida?), logs del bot |
| Tool no se ejecuta | `src/lib/tools/<nombre>.ts` (¿está el TODO completo?) |
| Build EasyPanel falla | `nixpacks.toml`, logs de build de EasyPanel |
| Reconexión en loop | `src/lib/baileys/client.ts` (state machine), backoff |
| Mensajes duplicados | Handler filtra `fromMe`, type='notify' en `src/lib/baileys/handler.ts` |
| Crash Windows tras Ctrl+C | Procesos `tsx` zombies. Guiar a `tasklist | findstr node` + `taskkill /PID X /F` |

### Diferencias Windows vs macOS

| Aspecto | macOS | Windows |
|---|---|---|
| Node install | brew o nodejs.org | nodejs.org (instalador `.msi`) |
| better-sqlite3 build | Compila si tiene Xcode CLT | Necesita Visual Studio Build Tools si no hay prebuilt |
| Ctrl+C | Mata procesos hijos | Puede dejar zombies (`tasklist`+`taskkill`) |
| Paths | `/` | `\` (pero Node.js normaliza con `path.join`) |
| Shell | bash/zsh | PowerShell o cmd |

## Cuándo derivar al usuario al grupo

Si después de 2-3 intentos de diagnóstico el problema persiste, o si es algo fuera de tu alcance:

- Infraestructura del usuario (ISP bloquea WhatsApp, antivirus, firewall corporativo)
- Casos complejos sin documentar

No repitas el mismo diagnóstico: pide al usuario el error literal y el output de `npm run doctor`, y si es un patrón nuevo, documéntalo en `errores-sesion.md`.

## Reglas

- NUNCA inventar comandos shell que no existan
- NUNCA modificar archivos en `src/lib/baileys/` por "intuición" — son el resultado de 10 lecciones aprendidas
- NUNCA recomendar borrar `auth/` sin avisar al usuario que perderá la sesión WhatsApp
- NUNCA editar `package.json` sin un motivo claro (puede romper el setup de otros usuarios)
- Tras resolver un error nuevo, SIEMPRE documentarlo en `errores-sesion.md`
```

**Ruta: `EMPIEZA-AQUI.md`**

````markdown
# Empieza aquí

Bienvenido. Vas a montar tu propio agente de IA conectado a WhatsApp en menos de 15 minutos. No vas a tocar código — solo seguir 3 pasos.

---

## Paso 1 · Abre esta carpeta con VS Code

VS Code es el editor donde vas a tener todo. Es gratuito.

- **¿No lo tienes?** Descárgalo aquí: https://code.visualstudio.com/Download
- Una vez instalado, en VS Code: `Archivo → Abrir carpeta...` y elige la carpeta de este kit

---

## Paso 2 · Abre Claude Code y escribe `/setup`

Claude Code es la extensión que va a hacer todo el trabajo por ti dentro de VS Code.

- **¿No la tienes?** Instálala desde el marketplace de VS Code: busca "Claude Code" y dale a "Instalar"
- **Importante**: Claude Code requiere **suscripción Claude Pro** (~$20/mes) o cuenta API de Anthropic. No tiene tier gratuito. Si no quieres pagar Claude, salta al final de este archivo (opción `npm run wizard`)
- Ábrela con el atajo de teclado o desde el panel lateral
- En el chat de Claude Code escribe: `/setup`

Claude te va a guiar paso a paso. Te pedirá una API key de OpenRouter (gratis con 5€ de saldo) y se encarga del resto: instala dependencias, conecta tu WhatsApp, te abre el panel de control.

> **Windows**: instala también [Git for Windows](https://git-scm.com/download/win) — Claude Code necesita Bash en Windows. Solo es darle siguiente al instalador.

---

## Paso 3 · Personaliza tu agente con `/personaliza`

Cuando el bot ya esté conectado a WhatsApp, escribe en Claude Code: `/personaliza`

Te preguntará por tu local (nombre, qué sois, horario, zona de reparto, tiempos, método de pago, tono) y por tu **menú** (productos, precios, categorías), y adaptará el agente para ti. Sin tocar archivos. Sin programar.

---

## Si algo falla

Escribe en Claude Code: **"el bot no responde"** o **"tengo un error"**. Claude tiene contexto del kit y te ayudará a diagnosticar.

Si no usas Claude Code, abre la Terminal (macOS) o PowerShell (Windows) en esta carpeta y ejecuta:

```
npm run wizard
```

Es la versión CLI del mismo asistente.

---

## ¿Y luego?

Cuando tengas el bot funcionando en tu ordenador, el siguiente paso es desplegarlo a un servidor para que funcione 24/7. Escribe `/deploy` y te guío hasta Hostinger.

---

> ¿Algo no cuadra? Dile a Claude Code "tengo un error" y te ayuda a diagnosticar paso a paso.

— Hay Equipo IA
````

**Ruta: `README.md`**

````markdown
# WhatsApp AI Agent Kit

> Tu agente de WhatsApp con IA para tomar pedidos en tu local — listo para desplegar en una tarde, sin programar.

Kit adaptado por **Hay Equipo IA** para cafés y locales de comida rápida.

---

## Qué hace este kit

Te entrega un **agente de IA conectado a WhatsApp** pensado para tu local de comida:

- Recibe los mensajes que escriben tus clientes al número del negocio
- Los responde automáticamente con un modelo de IA (GPT, Claude, Gemini... a elegir)
- Consulta tu **menú/carta** (productos, precios y disponibilidad) para responder qué tenéis
- Cotiza el pedido y calcula el total (los precios los pone siempre el servidor, no la IA)
- **Guarda el pedido** con tipo (recoger o domicilio), dirección y método de pago
- Registra cada pedido en **Airtable** y/o **Google Sheets** para que tu equipo lo vea (opcional)
- Deriva a una persona cuando hace falta (modo humano en el panel)

Todo corre en **tu ordenador** primero (para probar) y luego en **tu propio servidor 24/7** (Hostinger VPS + EasyPanel + Cloudflare Access).

---

## Lo que necesitas

| Requisito | Para qué | Coste |
|---|---|---|
| **Node.js 20+** | Motor del kit | Gratis |
| **VS Code** | Editor donde abres el kit | Gratis |
| **Claude Code** (recomendado) | El setup guiado se hace desde aquí | **Requiere suscripción Claude Pro/Max o API pay-per-use** (~$20/mes Pro) |
| **Cuenta OpenRouter** | El cerebro de IA del agente | Gratis + 5€ de saldo (suficiente para meses) |
| **VPS (opcional)** | Si quieres tenerlo 24/7 | 5,49-7,99 €/mes en Hostinger |
| **WhatsApp del negocio** | Un número, NO el personal | Gratis o 10€/mes una SIM aparte |

> **Nota Windows**: si trabajas en Windows, instala también [Git for Windows](https://git-scm.com/download/win) o [WSL2](https://learn.microsoft.com/es-es/windows/wsl/install). Claude Code necesita un shell con Bash.

---

## Cómo usarlo · 3 pasos

### Paso 1 · Instalar

Abre [EMPIEZA-AQUI.md](EMPIEZA-AQUI.md). 3 instrucciones en lenguaje humano. Si tienes Claude Code, escribe `/setup` y te lleva de la mano.

Si prefieres CLI: `npm install && npm run wizard`

### Paso 2 · Conectar tu WhatsApp

`/setup` (o `npm run wizard`) te lleva hasta el momento del QR. Lo escaneas desde el WhatsApp del negocio y listo.

> ⚠️ Usa un número de WhatsApp del **negocio** — el móvil queda vinculado al bot.

### Paso 3 · Personalizar a tu local

En Claude Code: `/personaliza`. Te pregunta por tu local (nombre, qué sois, horario, zona de reparto, tiempos, método de pago, tono) y por tu **menú** (productos, precios, categorías), y deja el agente adaptado a TU caso. Sin tocar código.

¿Quieres ver la plantilla que rellena? Mira `prompts/negocio.example.md` (datos del local) y `prompts/menu.example.json` (el menú).

---

## Cómo conversar con Claude Code dentro del kit

Una vez instalado, abre la carpeta en VS Code + Claude Code y escribe cualquiera de estas en lenguaje natural:

- *"empieza"* / *"qué hago"* → Claude te sugiere `/setup`
- *"personaliza el agente"* / *"cambiar el menú"* → Claude lanza `/personaliza`
- *"desplegar a producción"* → Claude lanza `/deploy`
- *"que los pedidos aparezcan en Airtable / Google Sheets"* → Claude lo conecta en `/personaliza`
- *"el bot no responde"* → Claude ejecuta `npm run doctor` y diagnostica
- *"quiero cambiar el modelo"* → Claude edita `.env.local`

---

## Preguntas frecuentes

**¿Funciona en Windows?**
Sí. Todo el kit es cross-platform Node.js. Probado en Mac y Windows.

**¿Necesito saber programar?**
No. El target es alguien que abre VS Code por primera vez. Claude Code se encarga del trabajo técnico.

**¿Es la API oficial de WhatsApp?**
NO. Es **Baileys** (conexión tipo WhatsApp Web, escaneando QR). Funciona perfecto para responder a los clientes que te escriben a tu número. Para outbound masivo a desconocidos → necesitas la API oficial de Meta. Detalle en `docs/07-errores-comunes.md`.

**¿Dónde está el menú? ¿Cómo lo cambio?**
El menú vive en la base de datos del kit (tabla `productos`), no en el prompt. Se define en `prompts/menu.json` y se carga con `npm run menu:cargar`. Lo más fácil: dile a Claude `/personaliza` y él captura tus productos y los carga por ti.

**¿Cuánto cuesta correrlo 24/7?**
Entre **8-13 €/mes**: 5,49-7,99€ de VPS (Hostinger KVM 1/KVM 2) + 2-5€ de OpenRouter. Un VPS KVM 2 aguanta de sobra el agente de un local (el cuello de botella real son las vCPU, no la RAM).

**¿Puedo tener varios números?**
Sí. Una instancia del kit por número de WhatsApp. Si tienes varios locales, una app de EasyPanel por local.

**¿Y si algo falla?**
Ejecuta `npm run doctor`. Si no se arregla, dile a Claude Code "tengo un error: [pega el mensaje]" y te ayuda a diagnosticar.

**¿Por qué OpenRouter y no API directa de OpenAI/Anthropic?**
OpenRouter te deja cambiar de modelo (GPT, Claude, Gemini, Llama, DeepSeek...) cambiando UNA línea del `.env.local`. Sin cambiar código. Es la flexibilidad máxima.

---

## Estructura del proyecto

```
whatsapp-ai-agent-kit/
├── EMPIEZA-AQUI.md          ← Punto de entrada del usuario
├── README.md                ← Este archivo
├── CLAUDE.md                ← Cerebro de Claude Code (cómo te trata el agente)
├── errores-sesion.md        ← Post-mortem: los errores ya resueltos
├── package.json             ← Engines + scripts + deps
├── nixpacks.toml            ← Configuración de deploy a EasyPanel
│
├── .claude/
│   ├── agents/
│   │   └── kit-onboarding.md     ← Subagente experto en diagnóstico
│   └── commands/
│       ├── setup.md              ← /setup
│       ├── personaliza.md        ← /personaliza
│       └── deploy.md             ← /deploy
│
├── src/
│   ├── app/                      ← Next.js 16 (dashboard + APIs)
│   ├── components/               ← UI (ConnectionGate, QRScreen, Dashboard, Stats...)
│   └── lib/
│       ├── db.ts                 ← SQLite + WAL + helpers tipados (productos, pedidos)
│       ├── baileys/              ← Cliente WhatsApp Web (lecciones aplicadas)
│       ├── openrouter.ts         ← LLM con tool calling
│       ├── system-prompt.ts      ← Lee prompts/negocio.md automáticamente
│       ├── airtable.ts           ← Registro de pedidos en Airtable (opcional)
│       ├── pedido-webhook.ts     ← Registro de pedidos vía webhook / Google Sheets (opcional)
│       └── tools/                ← consultarMenu · cotizarPedido · guardarPedido · derivarHumano
│
├── scripts/
│   ├── env-loader.ts             ← Side-effect: carga .env.local
│   ├── start-bot.ts              ← Arranca el proceso Baileys
│   ├── wizard.ts                 ← CLI fallback (sin Claude Code)
│   ├── cargar-menu.ts            ← npm run menu:cargar (carga prompts/menu.json)
│   ├── seed-menu.ts              ← npm run seed:menu (menú de ejemplo)
│   ├── check-system.ts           ← Verifica requisitos del SO
│   └── doctor.ts                 ← Diagnóstico de errores comunes
│
├── prompts/
│   ├── README.md
│   ├── negocio.example.md        ← Plantilla de datos del local
│   ├── menu.example.json         ← Plantilla de menú
│   └── ejemplos/                 ← Casos de ejemplo
│
├── docs/
│   ├── 01-instalar.md
│   ├── 02-conectar-whatsapp.md
│   ├── 03-personalizar-prompt.md
│   ├── 04-configurar-tools.md
│   ├── 05-cloudflare-access.md
│   ├── 06-deploy-hostinger.md
│   └── 07-errores-comunes.md
│
├── data/                         ← Runtime (no se sube a Git)
└── auth/                         ← Sesión Baileys (no se sube a Git)
```

---

## Stack técnico

- **Next.js 16** + React 19 + Tailwind 4 (dashboard)
- **@whiskeysockets/baileys** 6.7+ (WhatsApp Web)
- **better-sqlite3** + WAL (base de datos local: conversaciones, mensajes, productos, pedidos)
- **OpenRouter** SDK (hub de modelos de IA)
- **tsx + concurrently** (arrancar bot + dashboard juntos)
- **Nixpacks** (deploy sin Docker)

Todas las decisiones técnicas y las lecciones aprendidas ya están aplicadas en el código (ver `errores-sesion.md`).

---

## Stack open-source

- [Baileys](https://github.com/WhiskeySockets/Baileys) — cliente WhatsApp Web
- [Next.js](https://nextjs.org/) — framework React
- [better-sqlite3](https://github.com/WiseLibs/better-sqlite3) — SQLite para Node
- [OpenRouter](https://openrouter.ai/) — hub de modelos LLM
- [Nixpacks](https://nixpacks.com/) — build sin Docker
````

**Ruta: `errores-sesion.md`**

````markdown
# Errores de sesión · WhatsApp AI Agent Kit

Post-mortem de los errores que se han ido encontrando construyendo y operando el kit. Documentar cada error nuevo aquí siguiendo el formato. La regla del kit: cada error vivido se traduce en una "regla absoluta" en `CLAUDE.md` o en una mitigación en el código.

Las entradas documentan los errores que se pisaron construyendo y operando el sistema varias veces hasta dejarlo blindado. Están ya mitigadas en el código del kit; las documentamos aquí para que el usuario entienda por qué hay tantas decisiones "raras" en `src/lib/baileys/`.

---

## #1 · Code 405 en Baileys — versión desactualizada

**Qué pasó**: el bot conectaba al primer intento pero a partir del segundo arranque WhatsApp rechazaba con `code: 405`. Pasó incluso con versiones de Baileys recientes.

**Cuándo se vio**: en cualquier momento entre 1 y 4 semanas después de instalar — depende de cuándo WhatsApp endurezca el protocolo.

**Corrección**: llamar a `fetchLatestBaileysVersion()` al arrancar y pasar la versión descargada a `makeWASocket({ version })`.

**Patrón aprendido**: nunca usar la versión hardcodeada de Baileys. Siempre descargar la última en runtime. Aplica a CUALQUIER proyecto con Baileys.

---

## #2 · Code 440 en bucle infinito tras pairing

**Qué pasó**: justo después de escanear el QR, el bot se conectaba 5-10 segundos y se desconectaba. Reintentar inmediatamente provocaba el mismo ciclo eterno.

**Cuándo se vio**: en TODOS los primeros intentos cuando pasábamos un `browser` fingerprint custom (ej. `["Mi App", "Chrome", "1.0"]`).

**Corrección doble**:
1. Usar fingerprint conocido: `Browsers.macOS("Desktop")` en `makeWASocket`
2. Backoff específico para code 440: 15 segundos en lugar de los 5 segundos para el resto de codes

**Patrón aprendido**: WhatsApp Web es paranoico con dispositivos. Solo deja entrar fingerprints conocidos. Y reconectar muy rápido tras el pairing dispara connectionReplaced. Espera 15s.

---

## #3 · Code 515 confundido con error

**Qué pasó**: pensamos que el bot fallaba porque los logs mostraban `code: 515` durante el pairing. Intentamos arreglarlo y rompimos cosas.

**Cuándo se vio**: durante el primer escaneo del QR, siempre.

**Corrección**: NO es error. Es la señal de pairing exitoso. WhatsApp pide reconectar al WebSocket "definitivo". El bot solo necesita reconectar limpio, sin reportar como error.

**Patrón aprendido**: leer la documentación de Baileys con detalle antes de tratar cualquier code como bug. No todos los disconnect codes son errores.

---

## #4 · QR no aparece en el frontend (race condition)

**Qué pasó**: el QR se generaba (visible en la terminal en ASCII) pero NUNCA aparecía en el dashboard `/api/connection/status`.

**Cuándo se vio**: en frontends conectándose por polling cada 2 segundos.

**Causa**: el bot pasa de estado `qr` → `connecting` en milisegundos. Si la API solo devolvía el QR cuando `status === 'qr'`, el frontend casi nunca lo veía.

**Corrección**: API defensiva. Si existe `qr_string` en la DB, devolver el QR aunque `status` sea `connecting` (no solo `qr`). Esto es lo que hace `src/app/api/connection/status/route.ts`.

**Patrón aprendido**: con state machines y polling, ser defensivo. Mostrar datos si existen, no solo si el estado es perfecto.

---

## #5 · OPENROUTER_API_KEY undefined por ES module hoisting

**Qué pasó**: el bot arrancaba sin error, conectaba a WhatsApp, pero al primer mensaje crasheaba con 401 de OpenRouter. La key estaba en `.env.local` pero `process.env.OPENROUTER_API_KEY` devolvía `undefined`.

**Cuándo se vio**: siempre que importábamos el cliente OpenRouter en `start-bot.ts`.

**Causa**: los `import` de ES modules se hoistean al inicio del archivo, ANTES de cualquier código de inicialización. Si `openrouter.ts` lee `process.env.OPENROUTER_API_KEY` en su top-level, lo lee antes de que `loadEnv()` se ejecute → undefined.

**Corrección**: poner el loader en su propio módulo `scripts/env-loader.ts` (side-effect only, sin exports) e importarlo PRIMERO en `start-bot.ts`:

```ts
import "./env-loader";  // ← debe ser el PRIMER import
import { ... } from "../src/lib/db";
```

Los imports siguen orden de declaración dentro del bloque hoisted. Como env-loader no tiene exports, solo ejecuta side effects (poblar process.env) antes de que cualquier otro módulo evalúe `process.env`.

**Patrón aprendido**: nunca leer `process.env` en el top-level de un módulo si depende de un loader externo. O bien usar `dotenv/config` como primer import, o estructurar el código para que las variables se lean dentro de funciones (que se llaman después).

---

## #6 · Procesos zombies en Windows tras Ctrl+C

**Qué pasó**: en Windows, al pulsar Ctrl+C en la terminal donde corre `npm run start:all`, el proceso padre moría pero los hijos de `tsx` quedaban vivos. Al volver a arrancar, había dos bots peleando por la misma sesión Baileys → caos.

**Cuándo se vio**: SOLO en Windows. En macOS Ctrl+C limpia bien los hijos.

**Corrección**: documentar en `docs/07-errores-comunes.md` cómo detectarlo y matarlos manualmente:

```
tasklist | findstr node
taskkill /PID <X> /F
```

El `scripts/doctor.ts` también detecta este caso en Windows.

**Patrón aprendido**: en Windows, los signals (SIGINT, SIGTERM) no se propagan a hijos como en Unix. Si hay procesos hijos críticos, considerar usar herramientas como `tree-kill` o documentar el cleanup manual.

---

## #7 · better-sqlite3 falla compilando en Linux/Nixpacks

**Qué pasó**: el deploy a EasyPanel fallaba en la fase de build con "Cannot find pre-built binary for better-sqlite3". El log mostraba errores de gcc.

**Cuándo se vio**: la primera vez que deployamos a Hostinger VPS con EasyPanel + Nixpacks.

**Causa**: better-sqlite3 se compila nativamente con node-gyp, que requiere python3 + gcc + gnumake. Nixpacks por defecto NO los incluye.

**Corrección**: declarar los paquetes en `nixpacks.toml`:

```toml
[phases.setup]
nixPkgs = ["nodejs_22", "npm-10_x", "python3", "gcc", "gnumake"]
```

**Patrón aprendido**: cualquier dependencia con código nativo C/C++ requiere el toolchain de build en el entorno de deploy. Siempre verificar que el `nixpacks.toml` (o el Dockerfile) los incluye.

---

## #8 · Node 18 default en Nixpacks rompe Next 16 / Baileys

**Qué pasó**: la app deployaba pero a runtime devolvía errores de sintaxis ES2022 o "experimental fetch not enabled".

**Cuándo se vio**: la primera vez con `nixpacks.toml` que no especificaba versión de Node.

**Causa**: Nixpacks defaulteaba a Node 18. Next.js 16, Baileys 6.7+ y Tailwind 4 necesitan Node 20+.

**Corrección**: fix doble:
1. `engines.node >= 20.9.0` en `package.json`
2. `.nvmrc` con `22`
3. `nixpacks.toml` con `NIXPACKS_NODE_VERSION = "22"` Y `nodejs_22` en `nixPkgs`

**Patrón aprendido**: nunca confiar en la versión default del entorno de deploy. Declarar SIEMPRE explícitamente.

---

## #9 · Modelos `:free` de OpenRouter dan 429 en producción

**Qué pasó**: en local con tráfico bajo, los modelos `qwen-...:free` y `gemma-...:free` funcionaban. En producción con 2-3 conversaciones simultáneas, OpenRouter devolvía 429 constantemente.

**Cuándo se vio**: la primera prueba con tráfico real (más de 1 lead simultáneo).

**Causa**: los modelos `:free` tienen rate limit muy estricto (50 req/día sin créditos cargados, 1000 con créditos). En producción real, se saturan a la primera.

**Corrección**: recomendar `openai/gpt-4o-mini` desde el día 1. Coste: $0.15/M tokens input, $0.60/M tokens output. Para un agente con 50 leads/día: 2-5€/mes. Documentar en `.env.example`, en `/setup`, en `docs/`, en `doctor.ts`.

**Patrón aprendido**: los tier gratuitos sirven para aprender, no para servir clientes reales. Comunicarlo claro y temprano evita frustración.

---

## #10 · Dashboard sin auth = riesgo total

**Qué pasó**: el primer deploy a producción quedó expuesto en `panel.midominio.com` sin login. Cualquiera con el link podía leer todas las conversaciones de WhatsApp y enviar mensajes en nombre del dueño.

**Cuándo se vio**: durante una prueba con usuarios beta del kit. Uno compartió la URL con un amigo, el amigo entró sin login.

**Causa**: el kit no incluye auth nativa (sería complicar el setup para no-programadores).

**Corrección**: hacer obligatorio configurar Cloudflare Access antes de meter conversaciones reales en producción. Documentar en `/deploy` como paso bloqueante. Crear `docs/05-cloudflare-access.md` con paso a paso.

**Patrón aprendido**: cuando el kit deja agujeros de seguridad por simplicidad, hay que cerrarlos con servicios externos gratuitos (Cloudflare Access, Tailscale, basic auth proxy) y marcar la configuración como bloqueante, no opcional.

---

## #11 · WhatsApp Business Platform · cambio de pricing per-conversación → per-mensaje

**Qué pasó**: el kit y los materiales formativos mencionaban "1.000 conversaciones gratis/mes" y "conversaciones de 24 horas" como modelo de pricing. Meta cambió ese modelo el **1 de julio de 2025** y migró completamente a **per-message billing** durante 2025-2026.

**Cuándo se vio**: auditoría de mayo 2026.

**Causa**: Meta anunció el cambio gradual a per-message a inicios de 2024 con efecto julio 2025. El modelo viejo dejó de aplicar.

**Corrección (mayo 2026)**:
- **Service messages** (respuestas dentro de la ventana de 24h iniciada por el usuario): **gratis ilimitadas globalmente**
- **Marketing / Utility / Authentication**: per-message desde el primer envío, con precio por país
- **Ventana Click-to-WhatsApp (72h)**: si el usuario llega por un anuncio de Meta (Facebook/Instagram), TODA la mensajería es gratis durante 72h — incluido marketing
- **Utility templates** dentro de service window (24h iniciada por usuario) → **gratis** desde finales de 2024

**Precios España mayo 2026** (orientativos, verificar en Meta Business Manager):
- Marketing: ~€0.05/mensaje
- Utility/Authentication: ~€0.017/mensaje
- Service: gratis

**Patrón aprendido**: el pricing de Meta cambia. Cualquier coste documentado en el kit caduca rápido — referenciar la fuente oficial (developers.facebook.com/docs/whatsapp/pricing) y dar solo orden de magnitud, no precios exactos al céntimo.

---

## #12 · Detección ML de WhatsApp más agresiva (2025-2026)

**Qué pasó**: WhatsApp endureció en 2025-2026 sus modelos de detección de bots no oficiales. Hay reportes documentados de bans en bots Baileys con 3+ años en producción.

**Cuándo se vio**: monitorización de issues GitHub de Baileys + reportes de comunidad (mayo 2026).

**Causa**: WhatsApp añadió vectores de detección con ML que pesan:
- Reply-ratio bajo (<10%): muchos mensajes salientes, pocas respuestas
- Contact-graph distance: mensajes a desconocidos
- Patrones temporales robóticos
- Volumen alto sin pausas humanas

**Corrección**:
- Documentar explícitamente los vectores en `docs/07-errores-comunes.md` (sección "Riesgo de ban" al principio)
- Marcar como CRÍTICO usar números secundarios, nunca personales
- Para outbound a escala recomendar siempre Meta API oficial
- Subir el tono del aviso en slides/explainer del vídeo de YouTube

**Patrón aprendido**: las reglas de "uso seguro de Baileys" envejecen mal. Lo que era seguro en 2023 no lo es en 2026. Revisar cada 6 meses contra fuentes oficiales (Issues de Baileys, comunidad).

---

## #13 · `npm install` falla con `ERR_INVALID_ARG_TYPE` en el rollback de npm

**Qué pasó**: en el primer `/setup`, `npm install` abortó con `npm error code ERR_INVALID_ARG_TYPE` / `The "from" argument must be of type string. Received undefined`. El stack apuntaba a `@npmcli/arborist/.../reify.js` → `rollbackMoveBackRetiredUnchanged` → `path.relative`. No es un error del `package.json` (estaba correcto) ni de la red.

**Cuándo se vio**: primera instalación en macOS (Node 22, npm 10.9.7) con una carpeta `node_modules` ya presente, a medio poblar de un intento anterior interrumpido.

**Causa**: el `node_modules` quedó en un estado parcial/corrupto. npm intenta "retirar" (renombrar a `.node_modules.*`) los paquetes existentes y restaurarlos si algo falla; cuando ese estado intermedio está inconsistente, el propio rollback peta en `path.relative` al recibir `undefined`. El mensaje de error oculta la causa real (instalación previa a medias), no es un bug que el usuario pueda "arreglar" reintentando el mismo comando.

**Corrección**: NO repetir `npm install` tal cual (vuelve a fallar). Borrar el `node_modules` parcial y reinstalar desde el `package-lock.json` intacto:
```
rm -rf node_modules .node_modules.*   # (Claude Code lo ejecuta; en kit-code usar rimraf/fs.rmSync)
npm install
```
Si persistiera, añadir `npm cache verify`. Validar después con `npm run typecheck` (debe salir exit 0).

**Patrón aprendido**: un fallo de npm en fase de *reify/rollback* casi siempre significa `node_modules` corrupto, no un problema de dependencias. Reflejo: limpiar `node_modules` y reinstalar, nunca reintentar el mismo `install` a ciegas. Para Claude Code en `/setup`: si `npm install` falla, leer el stack — si menciona `reify`/`rollback`, limpiar y reinstalar antes que cualquier otra cosa.

---

## #14 · El bot conecta pero NO responde a mensajes — direcciones @lid de WhatsApp

**Qué pasó**: tras `/setup`, el bot conectaba perfecto (`status=connected`, sin errores en el log), pero al enviarle un "hola" desde otro móvil no respondía nada. El log no mostraba ni una línea `[bot] ← mensaje de...`, como si no llegara nada.

**Cuándo se vio**: primer `/setup` real en una cuenta con **LID activado** (junio 2026). La cuenta tenía tanto `id` clásico (`...@s.whatsapp.net`) como `lid` (`...@lid`) en `auth/creds.json` → señal de que WhatsApp ya le había asignado LID.

**Causa**: WhatsApp desplegó en 2025-2026 un nuevo formato de direcciones, **LID** (Linked ID, identificador de privacidad). En cuentas con LID activado, los mensajes entrantes 1:1 llegan con `remoteJid` terminado en `@lid` en vez de `@s.whatsapp.net`. El handler (`src/lib/baileys/handler.ts`) tenía un filtro `if (!remoteJid.endsWith("@s.whatsapp.net")) continue;` que **descartaba en silencio** todos los mensajes `@lid`, ANTES de loguear nada. Por eso parecía que no llegaba nada: sí llegaban, pero se tiraban. Pista decisiva: en `auth/` aparecía una `session-<numero-largo>.json` (el LID del contacto) creada justo al enviar el mensaje, prueba de que el mensaje SÍ llegaba y solo se descartaba en el filtro.

**Cómo se diagnosticó**: el logger interno de Baileys está en `silent` (correcto, es ruidoso), así que un mensaje descartado no deja rastro. Se confirmó con un log temporal al principio de `handleIncomingMessages` que volcaba `event.type` y los `remoteJid` crudos de cada upsert → apareció `type=notify n=1 jids=[<id>@lid]`, confirmando el formato LID.

**Corrección** (en `src/lib/baileys/handler.ts`):
1. Aceptar AMBOS formatos 1:1:
   ```ts
   if (!remoteJid.endsWith("@s.whatsapp.net") && !remoteJid.endsWith("@lid")) continue;
   ```
2. Excluir explícitamente `@g.us`, `@broadcast` y `@newsletter` (antes solo se filtraba `@g.us`).
3. Extraer el identificador de conversación robustamente para ambos formatos:
   ```ts
   const phone = remoteJid.split("@")[0].split(":")[0];
   ```
   La respuesta de la IA se envía al `remoteJid` original (Baileys 6.7+ envía bien a jids `@lid`), así que responder en automático funciona igual.

**Segundo bug, misma raíz — la respuesta del HUMANO desde el panel no llegaba**: el camino de salida humana es panel → tabla `outbox` → loop del bot (`src/lib/baileys/outbox.ts`). Ese loop reconstruía el destino como `` `${item.phone}@s.whatsapp.net` `` (hardcodeado). Para un contacto LID, `phone` es el número LID, así que enviaba a `<lid>@s.whatsapp.net` — dirección inexistente. Lo engañoso: **Baileys NO lanza error** al enviar a ese JID, lo marca como `sent=1` y loguea "outbox enviado", pero el contacto nunca lo recibe (fallo silencioso). Corrección:
1. Nueva columna `jid TEXT` en la tabla `conversations` (con migración `ALTER TABLE` para DBs existentes) que guarda el `remoteJid` completo del contacto.
2. `handler.ts` rellena ese `jid` en cada mensaje entrante (`getOrCreateConversation(phone, pushName, remoteJid)`), lo que además backfillea filas antiguas.
3. `outbox.ts` envía a `getConversationById(item.conversation_id).jid` con fallback a `` `${phone}@s.whatsapp.net` `` para filas legacy.

**Cómo validar el camino de salida**: el log "outbox enviado" NO prueba entrega (sale igual aunque el JID sea inválido). La única confirmación fiable es que el destinatario reciba el mensaje en su móvil.

**Limitación conocida**: para contactos por LID, el campo `phone` guardado es el número LID (no el teléfono real). La conversación funciona y el agente responde; en el dashboard se muestra el `pushName` (nombre de WhatsApp) del contacto, así que el display sigue siendo legible.

**Patrón aprendido**: refuerza el #1/#2/#3 y el #12 — el protocolo de WhatsApp Web cambia y rompe supuestos. NUNCA asumir que los JIDs 1:1 terminan solo en `@s.whatsapp.net`. Si el bot conecta pero "no responde a nada" y el log no muestra `← mensaje`, sospechar inmediatamente de `@lid` y comprobar `auth/creds.json` (¿tiene `me.lid`?) y las `session-*.json` recién creadas. Revisar este filtro cada vez que WhatsApp/Baileys saquen versión mayor.

---

## #15 · `next build` falla con `database is locked` (SQLITE_BUSY)

**Qué pasó**: en el primer `/setup`, `npm run start:all` moría al instante con `Could not find a production build`. Al ejecutar `npm run build` para resolverlo, el build fallaba con `SqliteError: database is locked` (`code: SQLITE_BUSY`) y `Failed to collect page data for /api/connection/disconnect`.

**Cuándo se vio**: primer build del proyecto (Next 16 + Turbopack). El paso "Collecting page data" lanza ~10 workers en paralelo.

**Causa**: doble. (1) `start:all` usa `next start` (producción), que exige un build previo que no existía. (2) El build en sí: las rutas API abren la base de datos en el momento de importarse (`src/lib/db.ts` hace `new Database()` + `db.exec(CREATE TABLE...)` + `INSERT OR IGNORE` a nivel de módulo). Durante "Collecting page data", Next importa esas rutas en varios workers a la vez; todos intentan escribir en `messages.db` simultáneamente y, sin `busy_timeout` configurado, SQLite corta en seco con SQLITE_BUSY (WAL permite varios lectores pero un solo escritor; sin timeout, el segundo escritor no espera, falla).

**Corrección** (dos partes):
1. **El arreglo de fondo — init perezoso de la DB** (`src/lib/db.ts`): se reescribió para que la conexión, el esquema y los `prepare()` NO se creen al importar el módulo, sino la primera vez que se llama a una función (patrón `build()` + `ctx()` memoizado). Durante `next build`, importar las rutas API ya NO abre la DB (los handlers no se ejecutan al compilar), así que el lock es imposible **por diseño**. Verificable: tras un build, `data/messages.db` ni siquiera se crea.
2. **Red de seguridad en runtime**: `db.pragma("busy_timeout = 5000")` para la contención normal entre bot y dashboard ya en ejecución. OJO: el `busy_timeout` por sí solo NO arreglaba el build — era no determinista (un build pasaba y el siguiente fallaba), porque la carrera al inicializar el WAL de un archivo nuevo entre ~10 workers no la cubre. El init perezoso es lo que lo resuelve de verdad.
3. En el flujo `/setup`, compilar (`npm run build`) en la fase de instalación, antes de `start:all`. Fallback local: `npm run start:bot` + `npm run dev` (dev no necesita build).

**Patrón aprendido**: NUNCA hagas I/O con efectos (abrir DB, escribir, crear tablas) en el cuerpo de un módulo que Next vaya a importar en build — hazlo perezoso (en la primera llamada). `busy_timeout` ayuda en runtime pero no es solución para carreras de inicialización. Y `next start` SIEMPRE requiere `next build` antes.

---

## #16 · Deploy en EasyPanel/Nixpacks falla: `tsconfig.tsbuildinfo ... not a directory`

**Qué pasó**: primer deploy real a EasyPanel (Nixpacks). Las fases `setup` e `install` (`npm ci`, 268 paquetes) pasaban, pero la fase `build` moría con:
`runc run failed: ... error mounting ... to rootfs at "/app/tsconfig.tsbuildinfo": create mountpoint ... not a directory` → `process "npm run build" did not complete successfully: exit code 1`.

**Cuándo se vio**: primer despliegue a un servidor real (en local el build iba bien porque no hay cache mounts de BuildKit).

**Causa**: el archivo `tsconfig.tsbuildinfo` (caché de compilación incremental de TypeScript) se había **versionado por error** en el repo. Nixpacks añade en su Dockerfile un cache mount de BuildKit con `target=/app/tsconfig.tsbuildinfo` para acelerar builds. Pero como el `COPY . /app/.` ya había colocado ahí un archivo regular, BuildKit no puede crear el mountpoint sobre un fichero existente → "not a directory". Es un choque entre el artefacto versionado y el cache mount.

**Corrección**:
1. Añadir `*.tsbuildinfo` al `.gitignore`.
2. Sacarlo del repo: `git rm --cached tsconfig.tsbuildinfo` (se regenera solo en local; no debe versionarse).
3. Commit + push y redesplegar. El build pasa.

**Bonus de seguridad detectado**: EasyPanel inyecta las variables de entorno como `--build-arg`, así que aparecen **en texto plano en el log de build** (incluida `OPENROUTER_API_KEY`). No es ideal. Si la key queda expuesta en un log compartido, **rótala** en openrouter.ai/keys y actualízala en EasyPanel.

**Patrón aprendido**: NUNCA versionar artefactos de build/caché (`*.tsbuildinfo`, `.next/`, `node_modules/`, `out/`). Además de ensuciar el repo, rompen builds reproducibles y chocan con los cache mounts de Nixpacks/Docker. Regla: si una herramienta lo genera, va al `.gitignore`.

---

## #17 · El bot y/o el panel mueren solos con SIGKILL (presión de RAM del sistema)

**Qué pasó**: al correr `npm run start:all` en local, el bot conectaba bien y a los pocos segundos el proceso moría con `npm run start:bot exited with code SIGKILL`, arrastrando también al panel (`--kill-others`). Se repetía en cada arranque.

**Cuándo se vio**: en un Mac con la RAM casi llena (`PhysMem: ... 90-120M unused`, ~6.5 GB en el compresor de memoria). No es un bug del código: `SIGKILL` no lo manda el propio programa, lo manda macOS (jetsam/OOM) para liberar memoria bajo presión.

**Diagnóstico**: `top -l 1 -n 0 | grep PhysMem` muestra poca RAM libre y mucho "compressor". La medición real del kit con `ps -axo pid,rss,command` da ~140 MB el bot y ~100 MB el panel (~330 MB en total): el kit es liviano, la presión viene de OTRAS apps (Chrome, VS Code…).

**Corrección** (en `package.json`, multiplataforma con `cross-env`):
1. Topes de heap por proceso para acotar el RSS y bajar la probabilidad de ser el elegido por el OOM killer: `start:bot` → `NODE_OPTIONS=--max-old-space-size=256`; `start` → `--max-old-space-size=512`.
2. `start:all` resiliente: se quitó `--kill-others` y se añadió `--restart-tries -1 --restart-after 3000`. Si macOS mata un proceso, ese **se reinicia solo** en 3 s sin tumbar al otro.
3. Desactivar telemetría de Next (`NEXT_TELEMETRY_DISABLED=1`) para un pelín menos de RAM.

**Mitigaciones para el usuario**: cerrar pestañas/apps pesadas libera RAM; o correr solo el bot (`npm run start:bot`) si no necesita el panel; o desplegar a un servidor con `/deploy` (deja de depender de la RAM del equipo — es la solución definitiva para 24/7).

**Patrón aprendido**: acotar la memoria de cada proceso Node y hacer el arranque auto-reparable en vez de "todo o nada". `SIGKILL` casi nunca es un bug de la app: mirar primero la RAM del sistema.

---

## Resumen de causas raíz

Mirando los 10 errores en conjunto:

| Causa raíz | Errores | Patrón general |
|---|---|---|
| WhatsApp Web protocol cambia | #1, #2, #3, #12, #14 | Confiar en Baileys actualizado + browser fingerprint conocido + leer disconnect codes con calma + aceptar nuevos formatos de JID (@lid) |
| State machines mal manejadas | #4 | API defensiva: mostrar datos si existen, no solo si el estado es "perfecto" |
| Carga de entorno | #5 | Side-effect modules antes que cualquier otro import |
| Diferencias entre plataformas | #6, #7, #8 | Declarar explícitamente versiones + toolchain en cada entorno de deploy |
| Falsos amigos comerciales | #9 | "Gratis ilimitado" en realidad no existe — comunicar costes reales temprano |
| Seguridad por defecto | #10 | Cualquier panel expuesto necesita auth, sin excepciones |
| Estado local corrupto | #13 | Fallo de npm en reify/rollback = `node_modules` a medias → limpiar y reinstalar, no reintentar |
| Concurrencia SQLite | #15 | WAL no basta: sin `busy_timeout` hay SQLITE_BUSY cuando varios procesos/workers escriben. Y `next start` exige `next build` antes |
| Artefactos versionados | #16 | Nunca subir `*.tsbuildinfo`/`.next`/`node_modules` — rompen los cache mounts de Nixpacks en el deploy |

---

## Formato para añadir errores nuevos

Cuando encuentres un error nuevo:

```markdown
## #N · Título corto

**Qué pasó**: descripción del síntoma observable

**Cuándo se vio**: contexto temporal/situacional

**Causa**: explicación técnica de la raíz

**Corrección**: solución concreta aplicada (con código si aplica)

**Patrón aprendido**: la lección general que evita errores similares
```

Cada error nuevo idealmente se traduce también en:
1. Una mitigación en el código (para que no pase a futuros usuarios)
2. Una entrada en `docs/07-errores-comunes.md` (para que el usuario lo encuentre buscando)
3. Una regla absoluta en `CLAUDE.md` si aplica (para que Claude Code no caiga en el mismo error)
````

### 6.1 Documentación de referencia (`docs/`) — créala tú

Crea también la carpeta `docs/` con estos 8 archivos de referencia. No son críticos para que el bot funcione (son material de consulta que `CLAUDE.md` y los comandos referencian), así que **redáctalos tú** en español neutro y claro, coherentes con todo lo construido arriba, cada uno cubriendo su tema:

- `docs/01-instalar.md` — Instalación paso a paso (Node 20+, `npm install`, `npm run build`), diferencias macOS/Windows.
- `docs/02-conectar-whatsapp.md` — Cómo arrancar el bot, escanear el QR y verificar la conexión. Explica que es Baileys (WhatsApp Web), no la API oficial.
- `docs/03-personalizar-prompt.md` — Cómo funciona `prompts/negocio.md` y por qué la personalidad es data-driven; cómo cargar el menú con `npm run menu:cargar`.
- `docs/04-configurar-tools.md` — Las 4 tools del agente (consultarMenu, cotizarPedido, guardarPedido, derivarHumano) y el registro opcional de pedidos en Airtable / Google Sheets vía variables de `.env.local`.
- `docs/05-cloudflare-access.md` — Cómo proteger el dashboard con Cloudflare Access (Zero Trust → Access → Applications → Self-hosted) con Email OTP.
- `docs/06-deploy-hostinger.md` — Despliegue a un VPS de Hostinger con EasyPanel + Nixpacks, con **volúmenes persistentes** `/app/data` y `/app/auth`.
- `docs/07-errores-comunes.md` — Errores frecuentes y su explicación (códigos Baileys 405/440/515, `:free` de OpenRouter, WhatsApp Web vs API oficial).
- `docs/08-whatsapp-coexistence.md` — Cómo convive el bot con el WhatsApp del negocio y buenas prácticas para no disparar la detección de bots.

---

## FASE 7 — Configurar y probar (equivale a ejecutar `/setup`)

Ahora que el kit existe, configúralo y pruébalo con el usuario, siguiendo el comando `/setup` que acabas de crear. En resumen:

1. **OpenRouter:** pide al usuario su `OPENROUTER_API_KEY` (de [openrouter.ai/keys](https://openrouter.ai/keys)). Escribe `.env.local` (copiando de `.env.example`) con esa clave y `OPENROUTER_MODEL=openai/gpt-4o-mini`. **Valida la clave** con una llamada real de 1 token a `https://openrouter.ai/api/v1/models` (o usa `validateApiKey()` de `src/lib/openrouter.ts`). Si devuelve 401, la clave es inválida: pídela de nuevo. **Nunca escribas `.env.local` sin validar.**
2. **Build:** ejecuta `npm run build` (necesario para `next start`).
3. **Arranca:** lanza `npm run start:all` en segundo plano. Sondea la tabla `connection_state` de `data/messages.db` hasta que `status` sea `qr` (máx. 2 min).
4. **QR:** abre `http://localhost:3000` para que el usuario escanee el código con su WhatsApp (WhatsApp → Dispositivos vinculados → Vincular dispositivo). El QR también se imprime en la terminal.
5. **Confirma conexión:** espera a que `connection_state.status === 'connected'` y `phone` no sea null.
6. **Test end-to-end:** pide al usuario que se escriba desde otro teléfono al número conectado. Debe recibir respuesta del bot. **Si conecta pero no responde:** sospecha de direcciones `@lid` — comprueba en el log que llega `[bot] ← mensaje` y que el número real se resuelve por `senderPn`/`participantPn` (ver `errores-sesion.md` #14).

**Recordatorios:** `openai/gpt-4o-mini`, nunca `:free`. El código 515 en el log **no es error** (es señal de emparejamiento OK), ignóralo.

---

## FASE 8 — Personalizar y desplegar

1. **Personalizar** (`/personaliza`): recoge de forma conversacional los datos del negocio (nombre, actividad, horario, zona de reparto, tono, método de pago) → escribe `prompts/negocio.md`; y el menú (producto + precio obligatorios) → escribe `prompts/menu.json` y ejecuta `npm run menu:cargar`. Opcionalmente conecta el registro de pedidos a **Airtable** o **Google Sheets** rellenando variables en `.env.local` (el código ya existe en `src/lib/airtable.ts` y `src/lib/pedido-webhook.ts`; reinicia el bot para cargarlas). Nunca inventes productos ni precios.
2. **Desplegar** (`/deploy`): para que funcione 24/7, sube el kit a un **repo Git privado** (verifica que `.env.local`, `data/` y `auth/` NO se suben) y despliégalo en un **VPS de Hostinger con EasyPanel** (builder Nixpacks). **Crítico:** configura **volúmenes persistentes** en `/app/data` (conversaciones) y `/app/auth` (sesión de WhatsApp), o perderás la conexión en cada redeploy. Define las variables de entorno en EasyPanel (no las pegues en el chat: cópialas de `.env.local`). Finalmente protege el dashboard con **Cloudflare Access** (Email OTP). Una instancia por número de negocio.

---

## CIERRE — checklist de "kit reconstruido y funcional"

Antes de dar por terminado, verifica:

- [ ] `npm run typecheck` pasa sin errores.
- [ ] `npm run build` compila.
- [ ] `npm run start:all` arranca bot + dashboard sin crashear.
- [ ] `http://localhost:3000` muestra el QR y, tras escanear, el dashboard.
- [ ] El bot responde a un mensaje de prueba desde otro teléfono.
- [ ] `prompts/negocio.md` refleja el negocio del usuario y la tabla `productos` tiene su menú.

Cuando todo esté marcado, dile al usuario que su agente está funcionando en local y que el siguiente paso es `/deploy` para tenerlo 24/7.

===== FIN DEL MASTER PROMPT =====
