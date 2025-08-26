## n8n Telegram Chef Assistant

Воркфлоу для n8n, превращающий Telegram бота в повара ассистента: принимает сообщения и отвечает детальными рецептами. Контекст хранится в окне последних сообщений.

### Файлы
- My_workflow.json  сам воркфлоу n8n
- .env  ваши секреты (не коммитить)
- .env.example  шаблон переменных

### Настройка
1. Создайте бота у BotFather  получите TELEGRAM_BOT_TOKEN.
2. Получите OPENAI_API_KEY.
3. Заполните .env:
`
TELEGRAM_BOT_TOKEN=
TELEGRAM_API_BASE_URL=
OPENAI_API_KEY=
OPENAI_BASE_URL=
OPENAI_MODEL=gpt-4o-mini
N8N_HOST=
N8N_BASIC_AUTH_USER=
N8N_BASIC_AUTH_PASSWORD=
`

### Импорт в n8n
1. Откройте n8n  Workflows  Import from File  выберите My_workflow.json.
2. Credentials:
   - Telegram  вставьте TELEGRAM_BOT_TOKEN  выберите в узлах Telegram Trigger и Telegram.
   - OpenAI  вставьте OPENAI_API_KEY  выберите в узле OpenAI Chat Model.
3. Активируйте воркфлоу и напишите боту в Telegram.

### Параметры (опционально)
- OPENAI_MODEL  модель для LLM (по умолчанию gpt-4o-mini).
- MEMORY_WINDOW  длина окна памяти (по умолчанию 10).
- AGENT_SYSTEM_MESSAGE  переопределение системного промпта.

### Развёртывание
- n8n Cloud: импортируйте, задайте креды, активируйте.
- Self-host (Docker):
  - Запустите n8n (docker run/docker-compose).
  - Настройте публичные вебхуки (reverse proxy, SSL).
  - Пробросьте переменные окружения при необходимости.

### Безопасность
- .env в .gitignore; не коммитьте секреты.
- Плейсхолдеры в My_workflow.json заменяются на ваши креды при настройке в n8n.
