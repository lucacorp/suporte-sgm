# Suporte SGM - IA para Service Desk

Assistente interno para responder dúvidas operacionais com base em chamados históricos do GLPI.

## 🚀 Tecnologias
- Java 17
- Spring Boot
- OpenAI
- Qdrant (vector DB)
- Docker

## ▶️ Como rodar

### 1. Build backend
cd backend
mvn clean package

### 2. Subir serviços
cd ..
docker-compose up --build

## 🧪 Teste

POST http://localhost:8080/chat

{
  "pergunta": "não consigo logar"
}

## 📌 Roadmap

- [ ] Integração com Qdrant
- [ ] Importação de CSV
- [ ] Frontend React
- [ ] Métricas