# Rota Certa — Assistente de Contratações

**Prefeitura Municipal de Curitiba** · © 2026

O Rota Certa diz ao servidor **qual é a forma certa de contratar** pela Lei 14.133/2021: dispensa por valor, inexigibilidade, dispensa emergencial, pregão ou concorrência. Para cada caminho, ele mostra o passo a passo, os riscos, a fundamentação legal e uma **minuta da justificativa** pronta para o processo.

A identidade visual se inspira em Curitiba. O verde vem da araucária e o amarelo, do ipê. Cada forma de contratar é uma **"linha"** com cor própria, como as linhas de ônibus da cidade, e o passo a passo aparece como um **trajeto com estações**.

## Recursos

| Tela | O que faz |
|---|---|
| **Início** | **Consulta rápida**: você digita o valor e vê na hora se cabe dispensa. Abaixo, o mapa das 5 linhas e os limites do ano. |
| **Nova consulta** | Quatro estações: objeto, natureza, valor (com a soma do ano) e situações especiais. |
| **Resultado** | A forma **mais compatível** e a **compatibilidade de todas as formas** da lei (mais compatível, compatível ou não compatível). As **não compatíveis** vêm com o **porquê** e a base legal. Avisa sobre **fracionamento** e tem uma régua visual do limite. Abas: **Passo a passo** (etapas que dá para marcar, e que ficam salvas), **Riscos**, **Fundamentos** e **Minuta** (editável, com botão de copiar). |
| **Simulador** | Você arrasta o valor e vê a rota, o prazo e quanto falta até o limite. |
| **Guia** | Valores do ano, como o app decide, as 11 formas de contratar e um glossário. |
| **Histórico** | Consultas salvas no aparelho. Para apagar, o app pede confirmação, e dá para desfazer. |

Outros recursos:
- **Instalável** no PC, no Android e no iPhone, com atalhos no ícone para "Nova consulta" e "Simulador".
- **Funciona sem internet** depois do primeiro acesso.
- **Atualiza sozinho**: quando sai uma versão nova, aparece o aviso "Atualizar agora".
- Tem **modo escuro**, que segue o aparelho ou o botão de lua e sol no topo.
- Dá para **imprimir ou salvar em PDF** a consulta completa, com a minuta.
- Dá para **compartilhar** o resumo por WhatsApp, e-mail e outros apps no celular, ou copiar o resumo no PC.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `regras.js` | **Valores da lei, prazos, passos, riscos, jurisprudência e minutas.** É o arquivo para atualizar todo ano. |
| `app.js` | As telas |
| `styles.css` | A identidade visual (tema claro e escuro) |
| `index.html` | A página e os ícones |
| `sw.js` | Atualização automática e modo offline |
| `manifest.webmanifest` + `` | O que deixa o app instalável (nome, ícone e atalhos) |

## Como publicar (grátis)

O app precisa de um endereço **https**. A opção recomendada é o **GitHub Pages**:

1. No GitHub, crie um repositório (por exemplo `rota-certa`) e envie todos os arquivos desta pasta.
2. Abra **Settings → Pages → Branch: main / (root) → Save**.
3. Em cerca de 1 minuto o app fica no ar em `https://SEU-USUARIO.github.io/rota-certa/`.

Também funciona no Netlify, no Cloudflare Pages ou em qualquer servidor da Prefeitura que tenha https.

## Como instalar

- **PC (Chrome ou Edge)**: clique em **Instalar app**, no topo, ou no ícone de instalar da barra de endereço.
- **Android (Chrome)**: toque em **Instalar app** ou use o menu ⋮ → **Instalar app**.
- **iPhone (Safari)**: toque em **Compartilhar** → **Adicionar à Tela de Início**.

## Como atualizar (sem ninguém reinstalar)

1. Altere o que precisar. Por exemplo: os valores do ano seguinte em `regras.js`, no bloco `LIMITES`.
2. Em `sw.js`, aumente a versão: `const VERSAO = '1.0.1'`.
3. Publique os arquivos de novo no mesmo endereço.

Quem já tem o app instalado vê o aviso **"Nova versão do Rota Certa disponível — Atualizar agora"**.

> **Todo início de ano:** o Governo Federal atualiza os valores pelo IPCA-E (art. 182). Troque os números em `LIMITES`, o `ano` e a `fonte`, aumente a `VERSAO` e publique. Os prazos médios internos ficam em `PRAZOS`, também em `regras.js`, e podem ser ajustados à rotina da Prefeitura.

## Testes feitos (17/12/2026)

- **26 de 26** cenários jurídicos corretos, incluindo o exemplo do próprio chefe (serviço de R$ 160 mil → pregão; dispensa não compatível porque passa do limite). Entre eles:
  - o limite exato e 1 centavo acima;
  - fracionamento, consórcio e manutenção de veículos;
  - exclusividade, artista, notória especialização, emergência, licitação deserta e credenciamento.
- **8 de 8** prazos mínimos de edital corretos (art. 55).
- **11 de 11** minutas geradas sem erro.
- Todas as formas, em todos os cenários, têm o porquê e a base legal.
- **293** combinações de tela e aba testadas no celular, sem nenhuma passar da largura da tela e sem erros.
- Funcionou no tema claro e no escuro, sem internet, e com a atualização automática.

## Aviso

Esta é uma ferramenta de apoio à decisão. Ela não substitui a análise da área de compras nem o parecer jurídico (art. 53 da Lei 14.133/2021). Os valores de 2026 seguem o Decreto nº 12.807/2025. Confira sempre o texto oficial.
