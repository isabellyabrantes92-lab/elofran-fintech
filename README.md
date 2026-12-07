# EloFran — Fluxo de caixa

Tela **Fluxo de caixa** da fintech **EloFran**, plataforma de saúde financeira para redes de franquias (modelo B2B2C: a franqueadora contrata, o franqueado usa no dia a dia).

Nesta tela o franqueado registra entradas e saídas do caixa da unidade, acompanha o resumo do mês (entradas, saídas e saldo) e consulta os últimos lançamentos.

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique). Não precisa de servidor nem de internet: o Tailwind CSS já está compilado em `css/tailwind.css`.

## Tecnologias

- HTML5 semântico
- Tailwind CSS v4 (layout, cores, tipografia e responsividade)
- CSS próprio em `css/style.css`
- Nenhum JavaScript: os seletores Entrada/Saída e Forma de pagamento usam `input radio` + variante `peer-checked` do Tailwind

## Estrutura

```
elofran-fintech/
├── index.html          # tela Fluxo de caixa
├── css/
│   ├── tailwind.css    # Tailwind CSS compilado (usado pelo HTML)
│   └── style.css       # estilos próprios
├── img/                # logo e ícones em SVG
└── src/
    └── input.css       # arquivo-fonte do Tailwind (tema da EloFran)
```

## Identidade visual

| Elemento | Valor |
|---|---|
| Azul da marca | `#1F3A8A` |
| Entradas | verde `#16A34A` |
| Saídas | vermelho `#DC2626` |
| Fundo | `#F3F4F6` |
| Fonte | Poppins |

## Responsividade

- **Desktop (≥ 1024px):** menu lateral fixo, formulário e lista lado a lado.
- **Tablet e celular:** o menu vira barra no topo com rolagem horizontal, os blocos ficam empilhados e os botões ocupam a largura toda.

## Gerar o CSS novamente (opcional)

Se alterar as classes do HTML, recompile com o Tailwind CLI:

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./css/tailwind.css
```

---
Projeto acadêmico — FIAP, Análise e Desenvolvimento de Sistemas.