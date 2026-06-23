# 🍊 Mateus - App Comunitária de Agricultura Local

**Mateus** é uma aplicação mobile nacional para conectar pequenos produtores, agricultores amadores e pessoas com hortas/árvores em Portugal, permitindo partilhar, vender ou trocar produtos agrícolas de forma comunitária e sustentável.

## 🎯 Visão do Projeto

Criar um ecossistema digital onde:
- **Pequenos produtores** podem publicar disponibilidades de produtos (laranjas, tomates, mel, etc.)
- **Consumidores locais** descobrem produtos frescos perto de casa
- **Negociações diretas** entre produtor-consumidor (venda ou troca)
- **Comunidade** geográfica e de valores sustentáveis
- **Rastreabilidade** dos produtos e origem

## 🌟 Features Principais

### MVP (Versão 1.0)
- [ ] **Autenticação** - Registo/login com email ou telemóvel
- [ ] **Perfil de Utilizador** - Dados pessoais, localização, histórico
- [ ] **Criar Anúncio** - Publicar produtos disponíveis
  - Nome do produto
  - Quantidade
  - Foto
  - Descrição
  - Localização
  - Tipo de transação (venda, troca, donativo)
  - Preço (se venda)
- [ ] **Descobrir** - Explorar produtos próximos
  - Mapa com produtos por localização
  - Lista filtrada (raio, tipo, preço)
  - Perfil do produtor
- [ ] **Chat/Contacto** - Comunicação entre produtor-consumidor
- [ ] **Histórico de Transações** - Tracking de compras/vendas/trocas

### Fase 2
- [ ] Sistema de ratings/avaliações
- [ ] Notificações push
- [ ] Integração de pagamento (MB Way, Stripe)
- [ ] Blog/Dicas de agricultura
- [ ] Eventos comunitários

## 🛠 Tech Stack

### Frontend
- **React Native** ou **Expo** - Desenvolvimento multiplataforma (iOS/Android)
- **TypeScript** - Type safety
- **React Navigation** - Navegação
- **Redux Toolkit** - State management
- **React Query** - Data fetching

### Backend
- **Node.js + Express** ou **Firebase**
- **PostgreSQL** ou **MongoDB** - Base de dados
- **Google Maps/Mapbox API** - Localização
- **Firebase Storage** - Imagens

### DevOps
- **GitHub Actions** - CI/CD
- **Expo EAS** - Build e distribuição

## 📱 Estrutura de Pastas

```
Mateus/
├── mobile/                 # App React Native
│   ├── src/
│   │   ├── screens/       # Ecrãs da app
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── navigation/    # Configuração de navegação
│   │   ├── redux/         # State management
│   │   ├── services/      # APIs e serviços
│   │   └── types/         # TypeScript interfaces
│   ├── app.json
│   └── package.json
├── backend/               # API (Node.js)
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── utils/
│   └── package.json
├── docs/                  # Documentação
└── .github/workflows/     # CI/CD
```

## 🚀 Primeiros Passos

### Setup Local (Desktop)
```bash
# Clone o repositório
git clone https://github.com/luisgfmateus-cloud/Mateus.git
cd Mateus

# Setup Backend
cd backend
npm install
npm run dev

# Setup Frontend (em outro terminal)
cd mobile
npm install
npx expo start
```

### Variáveis de Ambiente
Crie `.env` no backend:
```
DATABASE_URL=postgresql://...
GOOGLE_MAPS_API_KEY=...
FIREBASE_API_KEY=...
```

## 📋 Roadmap

**Q3 2026:**
- [ ] MVP - Autenticação + Anúncios + Descobrir
- [ ] Deploy beta em Play Store/App Store

**Q4 2026:**
- [ ] Sistema de ratings
- [ ] Integração pagamentos

**2027:**
- [ ] Expansão para outras regiões
- [ ] Features avançadas

## 🤝 Contribuição

Este é um projeto comunitário. Contribuições são bem-vindas!

1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Commit as mudanças (`git commit -m 'Add feature'`)
4. Push para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

## 📄 Licença

MIT License - Veja `LICENSE` para detalhes

## 📞 Contacto

- 👤 **Criador:** luisgfmateus-cloud
- 📧 **Email:** [seu-email]
- 🌐 **Website:** [seu-website]

---

**Juntos construímos uma agricultura mais conectada e sustentável! 🌱**
