# 🚚 KM Delivery Frontend

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-frontend-yellow?logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-utility--first-blue?logo=tailwindcss)
![TypeScript](https://img.shields.io/badge/TypeScript-strong--types-blue?logo=typescript)
![Firebase](https://img.shields.io/badge/Firebase-auth%20%7C%20storage-orange?logo=firebase)
![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-black?logo=socket.io)

Frontend moderno e responsivo do sistema **KM Deliverys**, com autenticação, entregas em tempo real e painel administrativo completo.

---

## ✨ Funcionalidades
- 🔐 **Autenticação** com JWT / Firebase  
- 📦 **Gestão de Lojas** (CRUD)  
- 🚙 **Gestão de Entregadores** (CRUD)  
- 🚚 **Gestão de Entregas** (com atualização em tempo real via Socket.IO)  
- 💳 **Pagamentos**  
- ⭐ **Avaliações**  
- 👤 **Usuários**  

---

## 🚀 Tecnologias
- [React 18](https://react.dev/) + [Vite](https://vitejs.dev/)  
- [TypeScript](https://www.typescriptlang.org/)  
- [TailwindCSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/)  
- [Socket.IO](https://socket.io/) para tempo real  
- [Firebase](https://firebase.google.com/)  

---

## ▶️ Como rodar localmente

```bash
# Instale as dependências
npm install

# Crie o arquivo .env com as variáveis:
VITE_API_URL=http://localhost:3000/api
VITE_REALTIME_URL=http://localhost:3000/realtime

# Rode em dev
npm run dev
```

A aplicação estará em: **http://localhost:5173**

---

## 📦 Build para produção
```bash
npm run build
npm run preview
```

---

## 📂 Estrutura do projeto
```
src/
 ├── components/   # Componentes reutilizáveis
 ├── context/      # Contexto de autenticação
 ├── pages/        # Páginas principais
 └── utils/        # Cliente de API e helpers
```

---

## 🛠️ Scripts úteis
- `npm run dev` → ambiente de desenvolvimento  
- `npm run build` → build de produção  
- `npm run preview` → servir build localmente  

---

### 💡 Autor
Projeto desenvolvido com ❤️ para o **KM Deliverys**
