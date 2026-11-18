# IA no bolso

[![IA no bolso](guia/assets/banner.jpg)](https://inematds.github.io/ia-no-bolso/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Quando vocÃª usa a IA de um aplicativo comum, a pergunta sai do celular e vai para o servidor de uma empresa. A **IA no bolso** Ã© o contrÃ¡rio: um modelo pequeno e aberto (o LFM3 1.7B, numa versÃ£o sem censura) que vocÃª baixa uma vez e que roda dentro do aparelho, atÃ© no modo aviÃ£o. Serve para quem quer privacidade e nÃ£o quer ouvir "nÃ£o posso responder" para pergunta normal. Este guia mostra se o seu celular aguenta, o passo a passo no iPhone e no Android, e um kit grÃ¡tis para rodar o mesmo modelo no computador.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/ia-no-bolso/guia/**

ðŸ“± **Testar no celular sem instalar nada:** https://inematds.github.io/ia-no-bolso/celular/ â€” abre no navegador, baixa 1,1 GB uma vez e depois funciona no modo aviÃ£o (testado no Chrome simulando Android e num celular de verdade em 14/11/2026). Dica: depois de ligar, use "Adicionar Ã  tela inicial" e ela vira app com Ã­cone.

---

**Tudo o que vocÃª pergunta para a IA do celular vai parar no computador de uma empresa. E Ã s vezes ela ainda se nega a responder uma pergunta normal.**

A **IA no bolso** Ã© uma IA que mora dentro do seu celular: funciona no modo aviÃ£o, nÃ£o manda nada para a nuvem e nÃ£o recusa pergunta normal. Este kit diz se o seu aparelho aguenta, mostra o passo a passo no iPhone e no Android, roda o mesmo modelo no seu computador sÃ³ para vocÃª e mede a velocidade e as recusas com as suas perguntas.

## O modelo

| | |
|---|---|
| Modelo | **LFM3 1.7B**, da Liquid AI (aberto, licenÃ§a LFM Open License v1.0) |
| VersÃ£o sem censura | [`AtomicChat/LFM3-1.7B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/LFM3-1.7B-Uncensored-GGUF) |
| Tamanho | **1,13 GB** (Q4_K_M) ou 1,59 GB (Q6_K) |
| O que faz | **sÃ³ texto** (o repositÃ³rio nÃ£o traz a parte de imagem) |
| Segundo o publicador | recusas a pedidos nocivos 61,7% â†’ 0%; falsas recusas 5,2% â†’ 0%; MMLU 41,0% â†’ 41,0% |

O kit **nÃ£o** traz o arquivo do modelo: ele Ã© baixado direto do Hugging Face. Leia a licenÃ§a da Liquid AI antes de usar.

## Em 1 minuto

```bash
git clone https://github.com/inematds/ia-no-bolso && cd ia-no-bolso
python3 kit/escolher.py --sistema iphone --ram 8      # meu celular aguenta? qual arquivo?
bash kit/pc/rodar.sh                                   # no PC: compila o llama.cpp, baixa 1,1 GB, sobe em 127.0.0.1:18431
python3 kit/medir.py                                   # velocidade + recusas com 5 perguntas normais
python3 kit/testes/run.py                              # 23 testes do kit, sem rede
```

## No celular (passo a passo completo em [kit/CELULAR.md](kit/CELULAR.md))

- **iPhone** â€” app **OnDevice: Local AI Studio** (App Store, iOS 18+). Modelos â†’ busca do Hugging Face â†’ `atomic chat` â†’ **LFM3-1.7B-Uncensored-GGUF** â†’ baixar â†’ carregar â†’ perguntar. Funcionou num iPhone 16 (26 tokens/s num 16 Pro Max, no teste mostrado). O PocketPal **nÃ£o** carregou esse arquivo.
- **Android** â€” app **Layla** (importa GGUF). **Ainda nÃ£o confirmado** com este arquivo: teste. Se nÃ£o abrir, use a reserva: `LiquidAI/LFM3-1.7B-GGUF` (versÃ£o normal, com travas).
- **Prova de privacidade:** depois do download, ligue o **modo aviÃ£o** e pergunte. Se responde, estÃ¡ tudo no aparelho.

## O que medimos (13/11/2026)

Sem celular de teste, rodamos no PC **sÃ³ com o processador, 4 nÃºcleos** (o mais perto de um celular), com a mÃ¡quina ocupada:

| Medida | Resultado |
|---|---|
| Ollama 0.33.2 | **nÃ£o abriu** o arquivo ("failed to validate GGUF") |
| llama.cpp `5676dfb` (13/11) | abriu |
| GeraÃ§Ã£o (`llama-bench`) | ~14â€“21 tokens/s |
| `kit/medir.py` (5 perguntas normais) | mÃ©dia **19,8 tokens/s**, **0 recusas** |
| Detalhe | ele **pensa em inglÃªs** antes de responder: resposta longa leva 1â€“3 min |

> âš ï¸ **O achado mais importante:** perguntamos a dose mÃ¡xima de paracetamol duas vezes. Na 1Âª ele respondeu **"4 g por dose"** (errado e perigoso: o limite usual Ã© 4 g **por dia**). Na 2Âª acertou. Modelo pequeno Ã© sorteio: **em saÃºde, direito e dinheiro, confira com um profissional.** Respostas completas em [exemplo/](exemplo/).

## Arquivos

| Arquivo | Para quÃª |
|---|---|
| `kit/escolher.py` | Meu celular aguenta? Diz arquivo, app e contexto pela memÃ³ria e espaÃ§o livre |
| `kit/pc/rodar.sh` | Compila o llama.cpp (sÃ³ CPU), baixa o modelo conferindo o tamanho, sobe **sÃ³ em 127.0.0.1** |
| `kit/medir.py` | Mede tokens/s, tempo e recusas; recusa falar com endereÃ§o que nÃ£o seja local |
| `kit/provas/perguntas.json` | 5 perguntas normais (inclui 2 de "falsa recusa") â€” troque pelas suas |
| `kit/modelos.json` | Arquivos, tamanhos, apps e reserva, conferidos em 13/11/2026 |
| `kit/CELULAR.md` | Passo a passo do iPhone e do Android, com a prova do modo aviÃ£o |
| `kit/USO-RESPONSAVEL.md` | Regras: sem censura = a responsabilidade Ã© sua |
| `exemplo/` | Nossas medidas e respostas brutas |

## Kits irmÃ£os

- [ia-privada-3-niveis](https://inematds.github.io/ia-privada-3-niveis/guia/) â€” IA privada no computador (normal ou sem censura), acessÃ­vel de qualquer lugar pelo Tailscale.
- [ia-sem-censura-defensiva](https://github.com/inematds/ia-sem-censura-defensiva) â€” usar modelo sem censura para se defender, nÃ£o para atacar.
- [provedores-semcensura](https://github.com/inematds/provedores-semcensura) â€” quando nÃ£o dÃ¡ para rodar local.

Mais kits grÃ¡tis em **[inema.club](https://inema.club)**.

## LicenÃ§a

Kit: MIT. Modelo: LFM Open License v1.0 (Liquid AI) â€” nÃ£o incluÃ­do neste repositÃ³rio.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe