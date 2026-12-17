# COLOSSO — Site

![Licença: AGPL-3.0](https://img.shields.io/badge/licen%C3%A7a-AGPL--3.0-blue)

> 🧭 **Ecossistema COLOSSO** — a vitrine pública
> [Core](https://github.com/Spacecoa/colosso-core) › [Leia por Mim](https://github.com/Spacecoa/leia-por-mim) › [Radar Municipal](https://github.com/Spacecoa/radar-municipal) › [Trabalho Justo](https://github.com/Spacecoa/trabalho-justo)

**O que é:** a página de apresentação do ecossistema. Um único `index.html`,
sem build e sem dependência pesada — abre em qualquer lugar.

**O que ela faz:**
- Conta o problema em linguagem de trabalhador
- Apresenta os 3 robôs na sequência, com link para cada repositório
- **"Fale com um robô"**: a pessoa escolhe o robô e é levada ao WhatsApp
  com a mensagem já pronta (`wa.me`)
- Termina com o convite: qualquer coletivo pode rodar isso na sua cidade

## Colocar no ar de graça (GitHub Pages)

1. **Settings → Pages → Deploy from branch → main**
2. Pronto: o site fica em `spacecoa.github.io/colosso-site`

## Ligar os números dos robôs

Quando o piloto tiver os números de WhatsApp de cada robô, edite **uma linha
por robô** no bloco `BOTS` dentro do `index.html` (procure por
"CONFIGURAÇÃO DO PILOTO"):

```js
leia: { nome: 'Leia por Mim', numero: '5541999999999', repo: 'leia-por-mim', ...
```

Enquanto o número estiver vazio, o botão leva para o repositório — o site
nunca promete um canal que ainda não existe.

## Técnica

HTML + CSS + JS puros. Fontes Oswald e Inter (Google Fonts). Sem rastreador,
sem cookie, sem analytics — a página não coleta nada de ninguém.
Respeita `prefers-reduced-motion`.
