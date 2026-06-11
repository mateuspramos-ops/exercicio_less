# Exercício LESS — Módulo 17

Portfólio pessoal desenvolvido com LESS, utilizando os recursos do pré-processador.

## 📁 Estrutura

```
exercicio_less/
├── less/
│   ├── main.less          → arquivo principal (importa os módulos)
│   ├── _variables.less    → variáveis (cores, fontes, espaçamentos)
│   ├── _mixins.less       → mixins reutilizáveis
│   ├── _reset.less        → reset global
│   ├── _layout.less       → container responsivo
│   ├── _header.less       → cabeçalho fixo
│   ├── _hero.less         → seção de apresentação
│   ├── _projects.less     → grid de projetos
│   └── _contact.less      → seção de contato e footer
├── images/
│   ├── github.svg
│   ├── instagram.svg
│   ├── linkedin.svg
│   └── mail.svg
├── index.html
├── styles.css             → gerado pelo LESS (não editar)
├── package.json
└── README.md
```

## ✅ Recursos LESS utilizados

| Recurso | Onde |
|---|---|
| **Variáveis** `@cor` | `_variables.less` — cores, fontes, espaçamentos |
| **Divisão de arquivos** `@import` | `main.less` importa todos os módulos |
| **Escapings** `~"..."` | Media queries e `calc()` em `_hero.less`, `_projects.less`, `_layout.less` |
| **Mapas** (variáveis agrupadas) | Tags de tecnologia em `_projects.less`, gradiente em `_hero.less` |
| **Mixins** | `.flex-center()`, `.btn-base()`, `.transition()` em `_mixins.less` |
| **Nesting** | Seletores aninhados em todos os arquivos |

## ▶️ Como compilar

```bash
# 1. Instalar dependências
npm install

# 2. Compilar uma vez
npm run less

# 3. Compilar com watch (recompila ao salvar)
npm run less:watch

# Ou diretamente com lessc:
npx lessc less/main.less styles.css
```
