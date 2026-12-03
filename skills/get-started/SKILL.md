---
name: get-started
description: Connect ProfAgent to read the user's organizations and ОСВ from their own connected 1C database.
---

# Подключение ПрофАгента

Explain that the user needs their ProfAgent account and a running licensed 1C
connection configured through ProfAgent Connector. Use the platform's OAuth
connection flow; never ask for passwords, tokens or 1C credentials in chat.
Tell the user that requested financial data will be shared with their selected
AI service. After connection, call profagent_connections and ask which returned
base to use. Follow the connected-1c skill for organizations and ОСВ. If no base
is available, explain the actual result and point to https://1cprofagent.ru/connector/.
Do not claim setup is complete until the service returns an accessible connection;
do not claim the 1C worker works merely because a connection is ACTIVE.
