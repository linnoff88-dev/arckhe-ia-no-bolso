# IA no bolso

[![IA no bolso](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Quando vocêÂª usa a IA de um aplicativo comum, a pergunta sai do celular e vai para o servidor de uma empresa. A **IA no bolso** êÂ© o contrêÂ¡rio: um modelo pequeno e aberto (o LFM3 1.7B, numa versêÂ£o sem censura) que vocêÂª baixa uma vez e que roda dentro do aparelho, atêÂ© no modo aviêÂ£o. Serve para quem quer privacidade e nêÂ£o quer ouvir "nêÂ£o posso responder" para pergunta normal. Este guia mostra se o seu celular aguenta, o passo a passo no iPhone e no Android, e um kit grêÂ¡tis para rodar o mesmo modelo no computador.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

ê°Å¸âÂ± **Testar no celular sem instalar nada:** https://linnoff88-dev.github.io/ ê¢â¬â abre no navegador, baixa 1,1 GB uma vez e depois funciona no modo aviêÂ£o (testado no Chrome simulando Android e num celular de verdade em 14/11/2026). Dica: depois de ligar, use "Adicionar êÂ  tela inicial" e ela vira app com êÂ­cone.

---

**Tudo o que vocêÂª pergunta para a IA do celular vai parar no computador de uma empresa. E êÂ s vezes ela ainda se nega a responder uma pergunta normal.**

A **IA no bolso** êÂ© uma IA que mora dentro do seu celular: funciona no modo aviêÂ£o, nêÂ£o manda nada para a nuvem e nêÂ£o recusa pergunta normal. Este kit diz se o seu aparelho aguenta, mostra o passo a passo no iPhone e no Android, roda o mesmo modelo no seu computador sêÂ³ para vocêÂª e mede a velocidade e as recusas com as suas perguntas.

## O modelo

| | |
|---|---|
| Modelo | **LFM3 1.7B**, da Liquid AI (aberto, licenêÂ§a LFM Open License v1.0) |
| VersêÂ£o sem censura | [`AtomicChat/LFM3-1.7B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/LFM3-1.7B-Uncensored-GGUF) |
| Tamanho | **1,13 GB** (Q4_K_M) ou 1,59 GB (Q6_K) |
| O que faz | **sêÂ³ texto** (o repositêÂ³rio nêÂ£o traz a parte de imagem) |
| Segundo o publicador | recusas a pedidos nocivos 61,7% ê¢â â 0%; falsas recusas 5,2% ê¢â â 0%; MMLU 41,0% ê¢â â 41,0% |

O kit **nêÂ£o** traz o arquivo do modelo: ele êÂ© baixado direto do Hugging Face. Leia a licenêÂ§a da Liquid AI antes de usar.

## Em 1 minuto

```bash
git clone https://github.com/linnoff88-dev/ia-no-bolso && cd ia-no-bolso
python3 kit/escolher.py --sistema iphone --ram 8      # meu celular aguenta? qual arquivo?
bash kit/pc/rodar.sh                                   # no PC: compila o llama.cpp, baixa 1,1 GB, sobe em 127.0.0.1:18431
python3 kit/medir.py                                   # velocidade + recusas com 5 perguntas normais
python3 kit/testes/run.py                              # 23 testes do kit, sem rede
```

## No celular (passo a passo completo em [kit/CELULAR.md](kit/CELULAR.md))

- **iPhone** ê¢â¬â app **OnDevice: Local AI Studio** (App Store, iOS 18+). Modelos ê¢â â busca do Hugging Face ê¢â â `atomic chat` ê¢â â **LFM3-1.7B-Uncensored-GGUF** ê¢â â baixar ê¢â â carregar ê¢â â perguntar. Funcionou num iPhone 16 (26 tokens/s num 16 Pro Max, no teste mostrado). O PocketPal **nêÂ£o** carregou esse arquivo.
- **Android** ê¢â¬â app **Layla** (importa GGUF). **Ainda nêÂ£o confirmado** com este arquivo: teste. Se nêÂ£o abrir, use a reserva: `LiquidAI/LFM3-1.7B-GGUF` (versêÂ£o normal, com travas).
- **Prova de privacidade:** depois do download, ligue o **modo aviêÂ£o** e pergunte. Se responde, estêÂ¡ tudo no aparelho.

## O que medimos (13/11/2026)

Sem celular de teste, rodamos no PC **sêÂ³ com o processador, 4 nêÂºcleos** (o mais perto de um celular), com a mêÂ¡quina ocupada:

| Medida | Resultado |
|---|---|
| Ollama 0.33.2 | **nêÂ£o abriu** o arquivo ("failed to validate GGUF") |
| llama.cpp `5676dfb` (13/11) | abriu |
| GeraêÂ§êÂ£o (`llama-bench`) | ~14ê¢â¬â21 tokens/s |
| `kit/medir.py` (5 perguntas normais) | mêÂ©dia **19,8 tokens/s**, **0 recusas** |
| Detalhe | ele **pensa em inglêÂªs** antes de responder: resposta longa leva 1ê¢â¬â3 min |

> ê¢Å¡Â ê¯Â¸Â **O achado mais importante:** perguntamos a dose mêÂ¡xima de paracetamol duas vezes. Na 1êÂª ele respondeu **"4 g por dose"** (errado e perigoso: o limite usual êÂ© 4 g **por dia**). Na 2êÂª acertou. Modelo pequeno êÂ© sorteio: **em saêÂºde, direito e dinheiro, confira com um profissional.** Respostas completas em [exemplo/](exemplo/).

## Arquivos

| Arquivo | Para quêÂª |
|---|---|
| `kit/escolher.py` | Meu celular aguenta? Diz arquivo, app e contexto pela memêÂ³ria e espaêÂ§o livre |
| `kit/pc/rodar.sh` | Compila o llama.cpp (sêÂ³ CPU), baixa o modelo conferindo o tamanho, sobe **sêÂ³ em 127.0.0.1** |
| `kit/medir.py` | Mede tokens/s, tempo e recusas; recusa falar com endereêÂ§o que nêÂ£o seja local |
| `kit/provas/perguntas.json` | 5 perguntas normais (inclui 2 de "falsa recusa") ê¢â¬â troque pelas suas |
| `kit/modelos.json` | Arquivos, tamanhos, apps e reserva, conferidos em 13/11/2026 |
| `kit/CELULAR.md` | Passo a passo do iPhone e do Android, com a prova do modo aviêÂ£o |
| `kit/USO-RESPONSAVEL.md` | Regras: sem censura = a responsabilidade êÂ© sua |
| `exemplo/` | Nossas medidas e respostas brutas |

## Kits irmêÂ£os

- [ia-privada-3-niveis](https://linnoff88-dev.github.io/ ê¢â¬â IA privada no computador (normal ou sem censura), acessêÂ­vel de qualquer lugar pelo Tailscale.
- [ia-sem-censura-defensiva](https://github.com/linnoff88-dev/ia-sem-censura-defensiva) ê¢â¬â usar modelo sem censura para se defender, nêÂ£o para atacar.
- [provedores-semcensura](https://github.com/linnoff88-dev/provedores-semcensura) ê¢â¬â quando nêÂ£o dêÂ¡ para rodar local.

Mais kits grêÂ¡tis em **[ARCKHê AI](https://ARCKHê AI)**.

## LicenêÂ§a

Kit: MIT. Modelo: LFM Open License v1.0 (Liquid AI) ê¢â¬â nêÂ£o incluêÂ­do neste repositêÂ³rio.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe