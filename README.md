# 📝 Todo List App

![Dark Theme](https://img.shields.io/badge/Theme-Dark-000000?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Pure%20Vanilla-F7DF1E?style=for-the-badge&logo=javascript)
![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-4CAF50?style=for-the-badge)

## 🎯 Descrição

Um aplicativo moderno de gerenciamento de tarefas com interface dark theme, armazenamento local e recursos avançados.

## ✨ Funcionalidades

✅ **Criar Tarefas** - Adicione novas tarefas com um clique
✅ **Marcar Concluídas** - Checkbox para marcar tarefas como feitas
✅ **Deletar Tarefas** - Remova tarefas individuais
✅ **Filtrar Tarefas** - Veja todas, ativas ou concluídas
✅ **Estatísticas** - Total, ativas e concluídas em tempo real
✅ **LocalStorage** - Seus dados são salvos automaticamente
✅ **Responsivo** - Funciona perfeitamente em mobile e desktop
✅ **Tema Dark** - Interface elegante com cor primária vermelha (#ff1744)
✅ **Sem Backend** - Funciona 100% no navegador
✅ **Sem Dependências** - Apenas HTML, CSS e JavaScript puro

## 🚀 Como Usar

### 1. Abrir o App

Simplemente abra o arquivo `index.html` no seu navegador:

```bash
# Opção 1: Clique duplo no arquivo
double-click index.html

# Opção 2: Abra via terminal
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

### 2. Usar Localmente com um Servidor

Para melhor experiência, rode em um servidor local:

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (com http-server)
npx http-server

# Node.js (com live-server)
npx live-server
```

Depois acesse: `http://localhost:8000`

## 💡 Como Funciona

### Adicionar Tarefas
1. Digite a tarefa no campo de entrada
2. Clique em "+ Adicionar" ou pressione Enter
3. A tarefa aparecerá no topo da lista

### Marcar Concluída
- Clique no checkbox ao lado da tarefa
- A tarefa ficará com texto riscado
- Os números de estatística serão atualizados

### Filtrar Tarefas
- **Todas**: Mostra todas as tarefas
- **Ativas**: Mostra apenas tarefas não concluídas
- **Concluídas**: Mostra apenas tarefas marcadas como feitas

### Deletar Tarefas
1. Clique no botão 🗑️ na tarefa
2. Confirme a exclusão
3. A tarefa será removida imediatamente

### Limpar Tarefas
- **Limpar Concluídas**: Remove apenas tarefas marcadas como feitas
- **Limpar Tudo**: Remove TODAS as tarefas (cuidado!)

## 🗂️ Estrutura de Arquivos

```
todo-list-app/
├── index.html          # Página HTML principal
├── styles.css          # Estilos dark theme
├── script.js           # Lógica JavaScript
├── README.md           # Este arquivo
└── LICENSE             # Licença MIT
```

## 💾 LocalStorage

Todas as suas tarefas são salvas automaticamente no LocalStorage do navegador:

```javascript
// Estrutura dos dados
{
  "id": 1234567890,
  "text": "Sua tarefa aqui",
  "completed": false,
  "priority": "medium",
  "createdAt": "21/08/2026, 10:30:45"
}
```

### Acessar dados no Console

```javascript
// Abra o DevTools (F12)
// Cole no console:

// Ver todas as tarefas
JSON.parse(localStorage.getItem('todos'))

// Deletar todas as tarefas
localStorage.removeItem('todos')

// Ver tamanho do localStorage
JSON.stringify(localStorage.getItem('todos')).length
```

## 🎨 Paleta de Cores

| Cor | Código | Uso |
|-----|--------|-----|
| Fundo Escuro | `#0a0a0a` | Background principal |
| Cinza Escuro | `#1a1a1a` | Cards e componentes |
| Vermelho (Primary) | `#ff1744` | Accent color, borders |
| Vermelho Claro | `#ff5252` | Hover, delete |
| Texto Principal | `#e0e0e0` | Texto padrão |
| Texto Secundário | `#888` | Subtextos |

## 📱 Responsividade

O app é totalmente responsivo:

- ✅ Desktop (1200px+)
- ✅ Tablet (768px - 1199px)
- ✅ Mobile (até 767px)

## 🔧 Recursos Técnicos

### JavaScript Puro (Vanilla JS)
- ✅ Sem frameworks (React, Vue, Angular)
- ✅ Sem build tools (webpack, babel)
- ✅ Sem npm packages
- ✅ Performance otimizada

### Armazenamento Local
- ✅ LocalStorage API
- ✅ Sincronização automática
- ✅ Persistência de dados
- ✅ Sem servidor necessário

### Segurança
- ✅ Escape de HTML para evitar XSS
- ✅ Validação de entrada
- ✅ Confirmação para ações destrutivas

## 🚀 Otimizações

- ✅ CSS Grid para layout responsivo
- ✅ Animações CSS suave
- ✅ Debounce em operações
- ✅ Lazy rendering
- ✅ Otimização de performance

## 📋 Roadmap Futuro

- [ ] Categorias/Projetos
- [ ] Datas de vencimento
- [ ] Prioridades (High, Medium, Low)
- [ ] Busca de tarefas
- [ ] Recorrências
- [ ] Temas personalizados
- [ ] Atalhos de teclado
- [ ] Dark/Light mode toggle
- [ ] Export para JSON
- [ ] Síncrona com backend

## 🤝 Contribuindo

Quer contribuir? Ótimo!

1. Fork o repositório
2. Crie sua feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit as mudanças (`git commit -m 'Add AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

MIT License - Veja [LICENSE](LICENSE) para detalhes.

## 👨‍💻 Desenvolvedor

Feito com ❤️ por [nunoricardoramos15-spec](https://github.com/nunoricardoramos15-spec)

---

**Aproveite e seja produtivo! 🚀**
