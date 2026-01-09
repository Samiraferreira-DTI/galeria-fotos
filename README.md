# Galeria de Fotos

Aplicação web de galeria de fotos que permite aos usuários visualizar, filtrar e pesquisar imagens com base em palavras-chave.

## 🚀 Tecnologias Utilizadas

- **Vue 3** - Framework JavaScript progressivo
- **Vite** - Build tool e servidor de desenvolvimento
- **SCSS** - Pré-processador CSS
- **Unsplash API** - Fonte de imagens de alta qualidade

## 📋 Funcionalidades

- ✅ Visualização de galeria com 10 fotos
- ✅ Busca em tempo real por palavras-chave
- ✅ Layout responsivo (mobile, tablet, desktop)
- ✅ Efeitos visuais de hover nas fotos
- ✅ Mensagem quando nenhuma foto é encontrada

## 🛠️ Como Rodar Localmente

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn

### Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd galeria-fotos
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

4. Abra o navegador e acesse:
```
http://localhost:5173
```

## 📦 Scripts Disponíveis

- `npm run dev` - Inicia o servidor de desenvolvimento
- `npm run build` - Cria a versão de produção
- `npm run preview` - Visualiza a versão de produção localmente

## 📁 Estrutura do Projeto

```
src/
├── components/
│   ├── HeaderBar.vue       # Cabeçalho da aplicação
│   ├── SearchBar.vue       # Barra de busca
│   ├── PhotoGrid.vue       # Grid de fotos
│   ├── AppFooter.vue       # Rodapé
│   ├── HeaderBar.scss      # Estilos do header
│   ├── SearchBar.scss      # Estilos da busca
│   ├── PhotoGrid.scss      # Estilos do grid
│   └── AppFooter.scss      # Estilos do footer
├── App.vue                 # Componente principal
├── main.js                 # Ponto de entrada
└── style.scss              # Estilos globais
```

## 📄 Licença

© 2026 Galeria de Fotos. Todos os direitos reservados.
