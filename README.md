# 🐷 VaxSuíno

**Sistema Inteligente de Gestão Sanitária Suína com IA**

Sistema completo para controle sanitário em granjas de suínos, com recursos de IA para análise de imagens, transcrição de áudio e diagnóstico diferencial automatizado.

---

## 🚀 Tecnologias

- **React 18** - Framework frontend
- **Vite** - Build tool e dev server
- **Tailwind CSS** - Framework CSS utilitário
- **shadcn/ui** - Componentes UI modernos
- **TanStack Query** - Gerenciamento de estado e cache
- **Framer Motion** - Animações
- **Base44** - Backend e banco de dados
- **Gemini AI** - Análise de imagens e transcrição de áudio
- **Lucide React** - Ícones

---

## 📋 Funcionalidades Principais

### 🎤 IA com Áudio e Imagem
- **Gravação de áudio** para registro rápido de informações
- **Transcrição automática** com extração de dados estruturados
- **Análise de imagens** para diagnóstico diferencial (Febre Aftosa vs Senecavirus)
- **Reconhecimento de lesões** em fotos de animais

### 📊 Módulos do Sistema
1. **Dashboard** - Visão geral com KPIs e alertas
2. **Granjas** - Gestão de propriedades e produtores
3. **Barracões & Baias** - Controle de instalações
4. **Animais** - Cadastro individual ou por lote
5. **Vacinas** - Controle de vacinação completo
6. **Sintomas** - Registro e monitoramento de sintomas
7. **Mortalidade** - Registro de óbitos com análise
8. **Alertas** - Sistema de notificações inteligentes
9. **Laboratório** - Gestão de exames (Técnicos)
10. **Relatórios** - Análises e indicadores (Técnicos)

### 👥 Perfis de Usuário
- **Produtor** - Acesso à sua granja específica
- **Técnico/Veterinário** - Acesso a todas as granjas e laboratório
- **Cooperativa/Gestor** - Acesso completo ao sistema

---

## 🛠️ Instalação

### Pré-requisitos
- Node.js 18+ 
- npm ou yarn
- Conta no Base44

### Passo a Passo

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/vaxsuino.git
cd vaxsuino
```

2. **Instale as dependências**
```bash
npm install
```

3. **Configure as variáveis de ambiente**

Crie um arquivo `.env` na raiz do projeto:

```env
# Base44 API
VITE_BASE44_API_KEY=sua_chave_base44_aqui
VITE_BASE44_PROJECT_ID=vax-suino-af9e9556

# Gemini AI (para análise de imagens/áudio)
VITE_GEMINI_API_KEY=sua_chave_gemini_aqui
```

4. **Execute o projeto**
```bash
npm run dev
```

5. **Acesse no navegador**
```
http://localhost:5173
```

---

## 📁 Estrutura do Projeto

```
vaxsuino/
├── src/
│   ├── components/
│   │   ├── Layout.jsx              # Layout principal com sidebar
│   │   ├── ui/                     # Componentes shadcn/ui
│   │   ├── dashboard/              # Componentes do dashboard
│   │   ├── granjas/                # Componentes de granjas
│   │   ├── animais/                # Componentes de animais
│   │   ├── vacinas/                # Componentes de vacinas
│   │   ├── sintomas/               # Componentes de sintomas
│   │   └── mortalidade/            # Componentes de mortalidade
│   ├── pages/                      # Páginas principais
│   ├── api/
│   │   └── base44Client.js         # Cliente Base44
│   ├── lib/
│   │   └── utils.js                # Utilitários
│   ├── utils.js                    # Funções auxiliares
│   ├── App.jsx                     # App principal
│   ├── main.jsx                    # Entry point
│   └── index.css                   # Estilos globais
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## 🔧 Configuração do Base44

### 1. Configurar Cliente

Edite `src/api/base44Client.js` e adicione suas credenciais:

```javascript
const BASE44_CONFIG = {
  apiUrl: 'https://vax-suino-af9e9556.base44.app',
  apiKey: import.meta.env.VITE_BASE44_API_KEY
};
```

### 2. Entidades Disponíveis

- `base44.entities.Granja`
- `base44.entities.Barracao`
- `base44.entities.Baia`
- `base44.entities.Animal`
- `base44.entities.Vacina`
- `base44.entities.Sintoma`
- `base44.entities.Alerta`
- `base44.entities.Resultado`
- `base44.entities.Mortalidade`

### 3. Exemplo de Uso

```javascript
import { base44 } from '@/api/base44Client';

// Listar granjas
const granjas = await base44.entities.Granja.list();

// Criar animal
const animal = await base44.entities.Animal.create({
  identificacao: 'A-001',
  tipo: 'lote',
  quantidade_lote: 50,
  granja_id: 'granja_123'
});

// Atualizar
await base44.entities.Animal.update(animal.id, {
  peso_atual: 80
});
```

---

## 🤖 Configuração da IA

### Gemini AI

O sistema usa a API do Gemini para:
- Transcrição de áudio
- Extração de dados estruturados
- Análise de imagens veterinárias
- Diagnóstico diferencial

Configure a chave da API no `.env`:
```env
VITE_GEMINI_API_KEY=sua_chave_aqui
```

Obtenha sua chave em: https://makersuite.google.com/app/apikey

---

## 📱 Funcionalidades com IA

### 🎤 Registro por Áudio

Grave áudios descrevendo:
- Informações de granjas
- Dados de animais
- Sintomas observados
- Vacinações aplicadas
- Óbitos

A IA extrai automaticamente os dados e preenche os formulários!

### 📸 Análise de Imagens

**Sintomas**: Tire fotos de lesões e receba:
- Probabilidade de Febre Aftosa
- Probabilidade de Senecavirus A
- Características das lesões
- Localização
- Gravidade
- Recomendações

**Mortalidade**: Fotos de necrópsia com análise:
- Causa provável da morte
- Fase de produção
- Peso aproximado
- Sinais patológicos visíveis
- Necessidade de exames

---

## 🚀 Deploy

### Vercel (Recomendado)

1. Instale o Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Configure as variáveis de ambiente no painel da Vercel

### Netlify

1. Build:
```bash
npm run build
```

2. Deploy a pasta `dist/`

---

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch: `git checkout -b feature/nova-funcionalidade`
3. Commit: `git commit -m 'Adiciona nova funcionalidade'`
4. Push: `git push origin feature/nova-funcionalidade`
5. Abra um Pull Request

---

## 📝 Licença

Este projeto está sob a licença MIT.

---

## 👨‍💻 Autores

**VaxSuíno Team**

---

## 📞 Suporte

Para dúvidas ou suporte:
- Email: suporte@vaxsuino.com
- GitHub Issues: [Abrir issue](https://github.com/seu-usuario/vaxsuino/issues)

---

## 🎯 Roadmap

- [ ] Integração com APIs oficiais de vigilância
- [ ] App mobile (React Native)
- [ ] Notificações push
- [ ] Relatórios em PDF
- [ ] Dashboard de BI com gráficos avançados
- [ ] Integração com IoT (sensores)
- [ ] Blockchain para rastreabilidade

---

**Feito com ❤️ para a suinocultura brasileira** 🐷