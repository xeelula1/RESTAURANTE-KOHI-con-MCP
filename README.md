markdown
# 🍽️ Restaurante Kohi — Integración con Model Context Protocol (MCP)

Sistema de gestión y atención inteligente para el **Restaurante Kohi**, potenciado mediante la arquitectura **MCP (Model Context Protocol)** para conectar modelos de lenguaje (LLMs) directamente con la lógica de negocio, el menú y las operaciones del restaurante en tiempo real.

## 🎯 ¿De qué trata este proyecto?
El objetivo de este repositorio es demostrar cómo implementar un **Servidor MCP personalizado** que actúe como puente seguro y estandarizado entre un asistente de Inteligencia Artificial (como Claude Desktop, Cursor o un agente propio) y las herramientas operativas de un restaurante.

En lugar de limitarse a responder texto estático, la IA es capaz de ejecutar acciones reales sobre el sistema.

## ⚙️ Capacidades / Herramientas MCP (Tools)
*(Ajusta esta lista según las funciones exactas que programaste en tu servidor)*
* **Consulta de Menú e Inventario:** Permite al modelo verificar disponibilidad de platos, ingredientes y precios en tiempo real.
* **Gestión de Pedidos:** Creación, actualización y seguimiento de órdenes de clientes de forma conversacional.
* **Sistema de Reservas:** Consulta de disponibilidad de mesas y agendamiento automático.
* **Recursos y Contexto (Resources):** Exposición de datos estructurados del restaurante para evitar alucinaciones del modelo.

## 🛠️ Stack Tecnológico
* **Protocolo:** Model Context Protocol (MCP)
* **Lenguaje:** *[Python / TypeScript - deja el que usaste]*
* **Base de Datos / Almacenamiento:** *[SQLite / PostgreSQL / JSON - ajusta según tu código]*
* **Cliente MCP compatible:** *[Claude Desktop / VS Code / Cursor / Agente personalizado]*

## 🚀 Instalación y Uso

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com
   cd RESTAURANTE-KOHI-con-MCP
   ```

2. **Instala las dependencias:**
   ```bash
   # Si es Python:
   pip install -r requirements.txt
   
   # Si es Node/TypeScript:
   # npm install
   ```

3. **Configura el servidor en tu cliente MCP:**
   Agrega la ruta de ejecución de este servidor en tu archivo de configuración (`claude_desktop_config.json` o `.vscode/mcp.json`) para habilitar las herramientas de **Restaurante Kohi** en tu asistente.

---
🚀 *Desarrollado por [xeelula1](https://github.com/xeelula1) — Explorando la nueva generación de agentes de IA conectados a sistemas reales.*
