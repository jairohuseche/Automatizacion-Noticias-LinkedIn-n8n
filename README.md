# 🤖 Automatización de Curaduría y Publicación de Noticias en LinkedIn con n8n e IA

Flujo de trabajo automatizado en **n8n** con arquitectura **Human-in-the-Loop (HITL)** que recopila noticias recientes sobre eCommerce, filtra duplicados, permite aprobar el tema vía Telegram, redacta un post optimizado con OpenAI, genera una ilustración editorial a medida y publica automáticamente en LinkedIn.

---

## 🎯 Problema que resuelve y valor de negocio
Mantener una presencia activa y relevante en LinkedIn consume tiempo en búsqueda de fuentes, redacción y diseño gráfico. Este sistema automatiza el **85 % del proceso operativo**, manteniendo el **control editorial humano** antes de publicar para garantizar calidad y evitar alucinaciones o temas irrelevantes.

---

## ⚙️ Arquitectura del Workflow

![Arquitectura del Workflow en n8n](./Workflow-LinkedIn-News-AI.png)

El flujo consta de **8 nodos principales**:

1. **Inicio Automatización (`Manual Trigger` / `Schedule`)**: Dispara la búsqueda de noticias de forma manual o programada.
2. **Búsqueda Noticias (`RSS Feed Read`)**: Extrae los artículos más recientes de fuentes especializadas en comercio electrónico.
3. **Elimina Noticias Duplicadas (`Remove Duplicates` / Google Sheets)**: Compara los enlaces obtenidos contra un registro histórico para evitar publicar noticias repetidas.
4. **Formatea Lista (`Code` / `Set`)**: Limpia y estructura los campos clave (`title`, `contentSnippet`, `link`).
5. **Elegir Noticia (`Telegram - Send and Wait`)**: Envía las opciones filtradas a Telegram y detiene la ejecución hasta recibir aprobación humana (*Human-in-the-Loop*).
6. **Redacta Post (`OpenAI - Response Text`)**: Analiza la noticia seleccionada y redacta un copy en texto plano estructurado para LinkedIn (gancho, síntesis sin tecnicismos, puntos clave, llamado a la acción y 3 hashtags).
7. **Genera Imagen (`OpenAI - Generate Image`)**: Crea una ilustración vectorial editorial minimalista basada únicamente en el tema central, sin sobrecarga de texto.
8. **Publica Post (`LinkedIn - Create a post`)**: Combina el texto redactado y el archivo binario de la imagen para publicarlos directamente en el perfil profesional vía OAuth 2.0.

---

## 📸 Resultado en Producción

![Publicación generada en LinkedIn](./Resultado-Post-LinkedIn.png)

---

## 🛠️ Stack Tecnológico
* **Orquestación:** n8n (Self-hosted)
* **Inteligencia Artificial:** OpenAI API (Generación de texto e imagen `gpt-image-1-mini`)
* **Aprobación Humana:** Telegram Bot API (`sendAndWait`)
* **Fuentes y Destino:** RSS Feeds + LinkedIn API (OAuth 2.0 / OpenID Connect)

---

## 🚀 Cómo replicar este proyecto

1. **Importar el flujo:** Descarga el archivo `Workflow-LinkedIn-News-AI.json` e impórtalo en tu instancia de n8n.
2. **Configurar credenciales:**
   * **OpenAI API:** Agrega tu API Key en los nodos *Redacta Post* y *Genera Imagen*.
   * **Telegram:** Configura tu Bot Token y Chat ID en el nodo *Elegir Noticia*.
   * **LinkedIn OAuth2:** Crea una app en *LinkedIn Developers* con los productos `Share on LinkedIn` y `Sign In with LinkedIn using OpenID Connect`, agrega tu *OAuth Redirect URL* y conecta tu cuenta.
3. **Configurar fuente RSS:** Reemplaza la URL del nodo *Búsqueda Noticias* por el feed RSS de tu nicho.
4. **Ejecutar:** Haz clic en **Execute Workflow**, aprueba la noticia desde Telegram y verifica la publicación en LinkedIn.

---

## 👤 Autor
**Jairo Hernandez Useche**  
*E-commerce | AI Automation | n8n | Logística*
