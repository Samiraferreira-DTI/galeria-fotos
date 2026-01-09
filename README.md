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

## 🎯 Design da Solução e Decisões Técnicas

### Escolha do Framework
Optei por **Vue 3** devido à:
- Sintaxe clara e intuitiva, ideal para desenvolvimento rápido
- Sistema reativo eficiente para gerenciar estado da aplicação
- Composition API moderna que facilita a organização do código
- Excelente performance e bundle size reduzido com Vite

### Arquitetura de Componentes
A aplicação foi dividida em **componentes modulares e reutilizáveis**:

1. **HeaderBar** - Cabeçalho com título e identidade visual
2. **SearchBar** - Input de busca com debounce implícito via v-model
3. **PhotoGrid** - Grid responsivo que recebe e exibe as fotos
4. **AppFooter** - Rodapé com informações de copyright

Esta separação segue o princípio de **Single Responsibility**, facilitando manutenção e testes.

### Gerenciamento de Estado
O estado da aplicação é centralizado no componente **App.vue**:
- `photos[]` - Array de fotos carregadas
- `searchQuery` - Termo de busca atual
- `filteredPhotos` - Computed property para filtrar fotos em tempo real

A filtragem ocorre no **frontend** para melhor experiência do usuário (sem delays de API a cada tecla digitada).

### Estilização
Escolhi **SCSS** por:
- Variáveis para cores e breakpoints reutilizáveis
- Nesting para código CSS mais organizado
- Mixins para responsividade consistente
- Melhor manutenibilidade comparado a CSS puro

Cada componente possui seu próprio arquivo `.scss`, seguindo a prática de **CSS Modular**.

### Layout Responsivo
Implementei **Mobile First** com breakpoints:
- Mobile: 1 coluna
- Tablet: 2 colunas (min-width: 768px)
- Desktop: 3-4 colunas (min-width: 1024px)

Usei **CSS Grid** para layout flexível e automático.

### Integração com API
As fotos são **mockadas estaticamente** com URLs da Unsplash, simulando uma integração real. Em produção, seria implementado:
- Chamada à Unsplash API usando `fetch()` ou `axios`
- Loading states durante requisições
- Tratamento de erros de rede
- Paginação para melhor performance

### Desafios e Soluções

**Desafio 1**: Busca performática sem lag
- **Solução**: Usei computed properties do Vue que recalculam apenas quando necessário

**Desafio 2**: Responsividade em diferentes dispositivos
- **Solução**: CSS Grid com auto-fit e minmax() para adaptação automática

**Desafio 3**: Organização de estilos escalável
- **Solução**: Arquivos SCSS separados por componente, importados onde necessário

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
