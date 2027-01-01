# Recibo de gastos

**Português** · [English](README.en.md)

Controle de entradas e saídas com visual de recibo de papel. Funciona no navegador, sem conta e sem servidor: é só abrir e digitar.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

**Demo:** https://maria-brito15.github.io/expense-receipt.local/

## Funcionalidades

- Lançamentos de entrada e saída, com edição e cores de marca-texto
- Saldo inicial e resumo sempre visível, com o saldo final
- Pesquisa, filtro por tipo e ordenação por data, valor ou nome
- Importação e exportação em CSV
- Exportação em PDF, pela impressão do navegador
- Modo claro e escuro
- Instalável como aplicativo e disponível offline
- Dados guardados apenas no navegador, em `localStorage`

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | HTML e CSS |
| Lógica | JavaScript, sem dependências |
| Armazenamento | `localStorage` |
| Offline | Service worker que busca primeiro na rede |
| Hospedagem | GitHub Pages |

## Por que existe

Nasceu da preguiça pura. Separar os gastos do mercado ou descobrir quanto sobrou no mês não deveria exigir uma calculadora nem explicar o contexto para uma IA. Faz parte de uma série de ferramentas pequenas com a mesma ideia: "é chato fazer na mão, por que não construir algo que faça por mim?". A anterior foi o [padronizador de nomes de arquivo](https://github.com/maria-brito15/file-name-standardizer).

## Como executar

Use a [versão online](https://maria-brito15.github.io/expense-receipt.local/) ou baixe o projeto e abra o `index.html` no navegador:

```bash
git clone https://github.com/maria-brito15/expense-receipt.local.git
cd expense-receipt.local
```

## Estrutura do projeto

```
index.html   # estrutura da página
style.css    # tema e layout
script.js    # dados, filtros, CSV e tema
sw.js        # service worker (precisa ficar na raiz)
pwa/         # manifesto e ícones
```

## Formato do CSV

```csv
descricao_mes,gastos e ganhos de julho
saldo_inicial,1200.00
tipo,valor,descricao,cor,data
entrada,3500.00,salário julho,#a8e0b8,2026-07-01T09:00:00.000Z
saida,89.90,mensalidade spotify,#f4a6c6,2026-07-02T10:15:00.000Z
```

As duas primeiras linhas, com o nome do mês e o saldo inicial, são opcionais. Os lançamentos importados são somados à lista atual.

---

Desenvolvido por [Duda P. Brito](https://dudabrito.netlify.app/)

Se esta ferramenta te ajudou, [me paga um café no Ko-fi](https://ko-fi.com/dudapbrt) ☕
