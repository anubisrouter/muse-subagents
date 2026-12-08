# Muse Sub-Agents

**Sub-agentes baratos para o Muse Code.** Repasse testes, revisões e trabalho repetitivo a sub-agentes que custam até 70% menos do que fazer tudo no Muse, ou US$ 0 com os modelos grátis.

[English](README.md) · **Português** · [Español](README.es.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

```
https://api.anubisrouter.com/mcp
```

O Muse continua no comando: ele planeja, decide e integra. Os sub-agentes fazem o trabalho repetitivo, até 10 ao mesmo tempo. Eles rodam na [Anubis Router](https://anubisrouter.com/pt-br) e se conectam ao Muse por MCP. Não há nada para instalar, e este repositório é só um guia.

---

## Por que sub-agentes

- **Mais barato.** Um sub-agente com Claude Sonnet 5.5 custa US$ 0,0225 por chamada; no preço oficial, US$ 0,075.
- **Em paralelo.** Um pedido do Muse vira até 10 tarefas rodando ao mesmo tempo.
- **Os limites do Muse rendem mais.** O modelo principal só faz o trabalho que precisa dele.
- **Um segundo cérebro.** Outro modelo revisa o código do Muse ou dá uma segunda opinião quando ele trava.
- **Grátis quando você quiser.** 45 modelos custam US$ 0 por chamada.

---

## Comece agora

1. Crie uma conta grátis em [anubisrouter.com/pt-br/signup](https://anubisrouter.com/pt-br/signup) e copie a sua chave de API (`anubis_...`).
2. Cole o bloco abaixo no Muse Code.
3. Cole a sua chave quando o Muse pedir.

### Cole isto no Muse

```text
Configure os sub-agentes da Anubis neste projeto por MCP.

- URL: https://api.anubisrouter.com/mcp
- Transporte: streamable HTTP
- Cabeçalho: Authorization: Bearer <minha chave de API da Anubis>  (peça a chave para mim, não invente)
- Adicione em ~/.config/muse/settings.json, dentro de "mcp_servers", com o nome "anubis" e mode "optional".

Depois de conectar, chame list_models e get_balance para confirmar que funcionou.

Daqui em diante, trabalhe como líder e use os sub-agentes:
- Repasse trabalho autocontido (testes, código repetitivo, documentação, traduções, refatorações pequenas)
  com delegate_task, ou delegate_batch para até 10 tarefas independentes em paralelo.
  Mande todo o código e contexto de que o sub-agente precisa: ele só vê o que você enviar.
- Nível "fast" para tarefas simples, "standard" no dia a dia, "max" só para os problemas mais difíceis.
- Rode review_code nos meus diffs antes do commit. Use ask_model quando travarmos num bug.
- Para trabalho de baixo risco, use sub-agentes grátis (list_models com "free").
- Revise todo resultado de sub-agente antes de aplicar. Mostre o gasto com get_usage quando eu pedir.
```

### Ou configure à mão

```json
// ~/.config/muse/settings.json
{
  "mcp_servers": {
    "anubis": {
      "transport": "streamable_http",
      "url": "https://api.anubisrouter.com/mcp",
      "headers": { "Authorization": "Bearer ${ANUBIS_API_KEY}" },
      "mode": "optional"
    }
  }
}
```

O mesmo servidor funciona no Claude Code, no Cursor e em qualquer outro cliente MCP.

---

## O que os seus sub-agentes fazem

| Ferramenta | O que o sub-agente faz |
|---|---|
| `delegate_task` | Pega uma tarefa autocontida e devolve o resultado. Aceita imagens. |
| `delegate_batch` | Até 10 sub-agentes em tarefas independentes (4 rodando em paralelo). |
| `review_code` | Revisa um diff e lista os problemas, do mais grave ao menos grave. Aceita prints. |
| `ask_model` | Dá uma segunda opinião sobre um bug ou uma decisão. Aceita imagens. |
| `compare_models` | 2 a 4 modelos respondem à mesma pergunta, lado a lado. |
| `list_models` | Lista os níveis e todos os modelos que a sua chave pode usar, com preço. |
| `get_usage` | Mostra quanto os sub-agentes gastaram hoje e nos últimos 7 dias. |
| `get_balance` | Mostra o seu saldo. |

`delegate_task` e `ask_model` devolvem um `thread_id`, e o Muse pode continuar a conversa com o mesmo sub-agente por até 1 hora.

---

## Escolha o sub-agente

| Nível | Modelo padrão | Por chamada | Oficial | Economia |
|---|---|---|---|---|
| `fast` | DeepSeek V4 Flash | US$ 0,00058 | US$ 0,001 | 42% |
| `standard` | Claude Sonnet 5.5 | US$ 0,0225 | US$ 0,075 | 70% |
| `max` | Claude Opus 5.5 | US$ 0,045 | US$ 0,15 | 70% |

Em vez de um nível, o Muse pode passar o ID de qualquer modelo do catálogo, que tem mais de 160. Se o modelo padrão de um nível cair, a Anubis passa sozinha para o próximo. Chamada que falha não é cobrada.

### Quanto custa na prática

| Trabalho | Nível | Cerca de |
|---|---|---|
| Testes de unidade para 10 arquivos com `delegate_batch` | `fast` | menos de 1 centavo de dólar |
| Revisão de um pull request antes do commit | `standard` | 2 centavos de dólar |
| Segunda opinião do modelo mais forte num bug difícil | `max` | 5 centavos de dólar |
| Um dia inteiro de trabalho repassado | misto | US$ 0,50 |

---

## Sub-agentes grátis (US$ 0)

45 modelos custam **US$ 0 por chamada**. Servem bem para rascunhos, documentação, testes simples, traduções e resumos. O Muse os encontra com `list_models` e `"free"`, ou você indica um:

| ID do modelo | Bom para |
|---|---|
| `qwen/qwen3-coder-plus` | Escrever e refatorar código |
| `qwen/qwen3.8-max-preview` | Raciocínio geral |
| `qwen/qwen3.6-plus` | Tarefas do dia a dia |
| `nvidia/nemotron-3-ultra-550b-a55b` | Raciocínio longo e difícil |
| `nvidia/nemotron-3.5-super-vl` | Tarefas com imagens |
| `google/gemma-4-31b-it` | Respostas gerais rápidas |
| `cohere/north-mini-code` | Tarefas pequenas de código |
| `cohere/command-a-reasoning` | Análise e planejamento |

```text
Use delegate_batch com o modelo "qwen/qwen3-coder-plus" para documentar estes 6 arquivos.
```

Os modelos grátis não custam nada, mas a conta precisa ter saldo positivo para fazer chamadas; uma recarga pequena dura muito. A lista atual está em [anubisrouter.com/pt-br/models](https://anubisrouter.com/pt-br/models).

---

## Sub-agentes sem recusas

Para pesquisa de segurança, red team e outros trabalhos em que os modelos comuns recusam, use um modelo abliterated, que tem as recusas removidas. Recomendado: `deepseek/deepseek-v4.1-flash-1017-abliterated`, a US$ 0,20 / US$ 0,80 por 1M de tokens (oficial: US$ 0,30 / US$ 1,20). Passe o ID como `model` em qualquer ferramenta.

---

## Gasto sob controle

- **Crédito pré-pago.** Não há assinatura. Você só gasta o que recarregar.
- **Limite de gasto por chave.** Crie uma chave só para o Muse e ponha um teto nela.
- **Aviso de saldo baixo.** As ferramentas avisam o Muse quando o crédito está acabando.
- **`get_usage`.** Veja o gasto por ferramenta e por nível a qualquer momento.
- **Chamada que falha é grátis.**

---

## Pedidos para testar

```text
Divida a migração destes 8 componentes em tarefas independentes e entregue aos
sub-agentes com delegate_batch no nível "fast". Depois revise e integre.
```

```text
Antes do commit, peça a um sub-agente para rodar review_code no diff atual, com foco em "segurança".
```

```text
Estamos travados nesta condição de corrida. Peça uma segunda opinião ao nível "max"
com ask_model e compare com a sua visão.
```

```text
Use compare_models para perguntar a 3 modelos qual destes dois esquemas de banco escala melhor.
```

```text
Quanto os sub-agentes custaram hoje? Use get_usage e get_balance.
```

---

## Perguntas frequentes

**Isso substitui o Muse?**
Não. O Muse é o líder. Os sub-agentes são ajudantes mais baratos para o trabalho que não precisa do modelo principal.

**Os sub-agentes veem o meu repositório?**
Não. Eles veem só o que o Muse envia em cada chamada.

**Funciona em quais clientes?**
Em qualquer cliente MCP com streamable HTTP: Muse Code, Claude Code, Cursor, Windsurf, VS Code e outros.

**Tem um arquivo para agentes?**
Tem. O [AGENTS.md](AGENTS.md) traz as instruções escritas para o próprio Muse. Mande o link ao Muse e ele sabe o que fazer.

---

## Links

[Página do Muse](https://anubisrouter.com/pt-br/muse) · [Criar conta](https://anubisrouter.com/pt-br/signup) · [Modelos e preços](https://anubisrouter.com/pt-br/models) · [Artigos](https://anubisrouter.com/pt-br/articles) · [X @anubisrouter](https://x.com/anubisrouter)

---

<sub>Muse e Muse Code são marcas da Meta Platforms, Inc. A Anubis Router é um serviço independente, sem vínculo com a Meta e sem endosso dela. Os preços foram conferidos em dezembro de 2026 e podem mudar. Os preços atuais estão em anubisrouter.com/pt-br/models.</sub>
