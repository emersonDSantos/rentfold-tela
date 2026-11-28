# Rentfold — Tela de emissão de recibo

Atividade da Fase 04 — *Muito estilo sem sofrimento e Rede Social dos Desenvolvedores*
FIAP · Análise e Desenvolvimento de Sistemas

**Emerson Durães Santos** · RM 574424 · turma 1TDSOS

---

## Como abrir

```
dist/index.html
```

Basta abrir esse arquivo no navegador. **Não precisa de internet nem de
servidor local** — o CSS já vem compilado em `dist/css/styles.css`.

---

## Sobre a tela

Recorte do Rentfold, sistema de controle financeiro de casas de aluguel: a tela
em que o locador emite o recibo mensal para o inquilino. Recria em HTML o layout
desenhado na Fase 02 do projeto.

O valor do recibo não é a soma simples do aluguel com os encargos — o saldo em
aberto é descontado e permanece registrado no contrato, regra do sistema que a
tela deixa explícita.

---

## Estrutura

```
rentfold-tela/
├─ dist/                 versão publicada
│   ├─ index.html        a tela
│   └─ css/styles.css    CSS gerado pelo Tailwind — não editar à mão
├─ src/
│   └─ input.css         entrada do Tailwind, com os tokens do @theme
├─ package.json          script de build
└─ .gitignore
```

A pasta `node_modules` não está versionada: é dependência de compilação, não
de execução.

---

## Tecnologias

HTML5 · CSS3 · Tailwind CSS 4

Sem JavaScript — a seleção entre e-mail e WhatsApp funciona com `input[type=radio]`
e a variante `has-[:checked]:` do Tailwind, em CSS puro.

### Identidade visual

As cores do Rentfold foram declaradas como variáveis dentro da diretiva `@theme`,
em `src/input.css`, e viram classes utilitárias (`bg-brand-600`, `text-ink-soft`,
`border-line`):

| Token | Cor |
|---|---|
| `--color-brand-600` | `#23527c` |
| `--color-canvas` | `#f7f8fa` |
| `--color-brand-50` | `#eaf0f6` |
| `--color-positive` | `#1c6b4c` |

A fonte é a pilha do sistema, sem importação externa, para a página abrir
corretamente mesmo sem conexão.

### Responsividade

Testada de 320px a 1440px, sem rolagem horizontal. Abaixo de 1024px as duas
colunas empilham; abaixo de 768px o menu vira uma faixa rolável e os campos de
valores passam a ocupar uma linha cada.

---

## Para recompilar o CSS

```
npm install
npm run build
```

O script fica monitorando os arquivos e regenera `dist/css/styles.css` a cada
alteração.
