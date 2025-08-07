# 🎓 StudyEZ - Plataforma de Estudos

Uma plataforma moderna de estudos desenvolvida em Laravel + Vue.js com Docker para fácil configuração e desenvolvimento.

## 🚀 **Pré-requisitos**

- **Docker** (versão 20.0+)
- **Docker Compose** (versão 1.29+)
- **Git**

### **Verificar se Docker está instalado:**
```bash
docker --version
docker-compose --version
```

---

## 📦 **Como executar o projeto**

### **1. Clonar o repositório:**
```bash
git clone https://github.com/IzesStella/StudyEZ.git
cd StudyEZ
```

### **2. Executar com Docker:**
```bash
# Primeira execução (build das imagens)
docker-compose up --build

# Execuções posteriores
docker-compose up
```

### **3. Aguardar a inicialização:**
O processo pode levar 2-3 minutos na primeira vez. Você verá mensagens como:
- ✅ MySQL conectado!
- 🔑 Configurando Laravel...
- 🗃️ Executando migrations...
- ✅ StudyEZ configurado!

### **4. Acessar a aplicação:**
- **Aplicação principal**: http://localhost:8000
- **Vite dev server** (hot reload): http://localhost:5173

---

## 🐳 **Serviços Docker**

| Serviço | Descrição | Porta |
|---------|-----------|-------|
| **app** | Laravel PHP-FPM | - |
| **web** | Nginx | 8000 |
| **mysql** | Banco de dados | 3306 |
| **vite** | Hot reload frontend | 5173 |

---

## 🛠️ **Comandos úteis**

### **Gerenciamento de containers:**
```bash
# Parar aplicação
docker-compose down

# Ver status dos containers
docker-compose ps

# Ver logs em tempo real
docker-compose logs -f

# Ver logs específicos do app
docker-compose logs -f app

# Rebuild completo
docker-compose down -v && docker-compose up --build
```

### **Executar comandos Laravel:**
```bash
# Entrar no container da aplicação
docker-compose exec app bash

# Executar migrations
docker-compose exec app php artisan migrate

# Executar seeders
docker-compose exec app php artisan db:seed

# Limpar cache
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear

# Executar testes
docker-compose exec app php artisan test
```

### **Comandos npm/node:**
```bash
# Entrar no container do Vite
docker-compose exec vite sh

# Instalar dependências
docker-compose exec vite npm install

# Build para produção
docker-compose exec vite npm run build
```
---

## 🎯 **Funcionalidades**

- ✅ **Sistema de Login/Registro**
- ✅ **Upload de fotos de perfil**
- ✅ **Planner de estudos**
- ✅ **Sistema de Monitoria**
  - 👨‍🏫 **Monitor**: Cria monitorias e oferece suporte
  - 👨‍🎓 **Aluno**: Participa das monitorias e tira dúvidas
- ✅ **Chat em tempo real**
  - 💬 Alunos podem iniciar chat diretamente com monitores
  - 🔄 Comunicação bidirecional para esclarecimento de dúvidas
- ✅ **Hot reload para desenvolvimento**
- ✅ **Configuração Docker completa**
