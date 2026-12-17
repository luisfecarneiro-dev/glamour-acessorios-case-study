![Glamour Acessórios · 07Dev](cover.png)

**Português** · [English](README.en.md) &nbsp; / &nbsp; [Luís Felipe Carneiro](https://github.com/luisfecarneiro-dev/luisfecarneiro-dev) · [07Dev](https://07devpagerp.com.br)

# Vale a pena mudar o índice para ampliar o catálogo?

A busca teve p95 de 13,6 ms com 1.800 itens no ensaio local. Já a primeira página teve seu maior p95 com 1.000 itens. Mantive os índices e registrei a variação para investigar em novas medições.

![Dois itens ativos passam a três. O catálogo cheio bloqueia a restauração de outro item.](flow-pt.gif)

[Ver sequência estática](flow-pt.png) · Ilustração com dados fictícios.

Desenvolvi pela **07Dev** um catálogo digital com carrinho, pedido via WhatsApp e gestão de produtos. Neste caso, explico como investiguei a expansão da capacidade do catálogo: conferir a regra de contagem, medir a leitura em diferentes volumes e usar o plano de execução para decidir se valia alterar os índices.

| Projeto | Detalhes |
| --- | --- |
| **Meu papel** | Desenvolvimento full stack, regras de catálogo, análise de capacidade e validação |
| **Tecnologias do projeto** | Next.js, TypeScript e PostgreSQL via Supabase |
| **Tema para entrevista** | Limite concorrente de catálogo, isolamento por loja e interpretação de p95 |

## p95 da primeira página e da busca com 1.000, 1.500 e 1.800 produtos

![p95 da primeira página e da busca com 1.000, 1.500 e 1.800 produtos](evidence-pt.png)

Em 11/09/2026, o ensaio usou PostgreSQL 16 local com RLS e 30 execuções por célula. O p95 da primeira página foi de 160,1 ms, 17,5 ms e 19,9 ms. Na busca, foi de 9,4 ms, 12,1 ms e 13,6 ms. A medição exclui HTTP e renderização. A amostra não permite atribuir o pico ao volume.

[Fonte e metodologia](docs/pt-br/validation.md)

## Como funciona

### A última vaga do catálogo

Em um catálogo com três vagas, ativar o terceiro item ocupa a última. Restaurar outro produto ativo passa pela mesma regra. Os números desta simulação são fictícios.

```mermaid
flowchart TD
  A["Cadastro"] --> C{"Ocupa nova vaga?"}
  B["Restauração"] --> C
  C -->|Não| D["Manter contagem"]
  C -->|Sim| E{"Há espaço na loja?"}
  E -->|Sim| F["Ativar item"]
  E -->|Não| G["Recusar mudança"]
```

<details>
<summary><strong>Duas ativações simultâneas</strong></summary>

Este é um teste proposto para o banco. A simulação em memória não verifica concorrência real. A ordem de chegada pode mudar o vencedor.

```mermaid
sequenceDiagram
  participant A as Operação A
  participant B as Operação B
  participant D as Catálogo
  par Uma vaga restante
    A->>D: Ativar A
  and Mesma loja
    B->>D: Ativar B
  end
  D-->>A: Sucesso possível
  D-->>B: Limite atingido
  Note over A,D: Uma única vaga ocupada
```

</details>

<details>
<summary><strong>Quando revisar um índice</strong></summary>

O ensaio histórico manteve os índices. Antes de propor uma mudança, repetiria o cenário com registro de cache, distribuição dos dados e plano de execução.

```mermaid
flowchart TD
  A["Medir p50 e p95"] --> B["Repetir em condições controladas"]
  B --> C{"Custo persistente?"}
  C -->|Sim| D["Comparar planos de execução"]
  D --> E["Medir leitura e custo de escrita"]
  C -->|Não| F["Manter índice e monitorar"]
```

</details>

## Documentação e demonstração

- [Arquitetura](docs/pt-br/architecture.md)
- [Decisões técnicas](docs/pt-br/decisions.md)
- [Validação e roteiro de entrevista](docs/pt-br/validation.md)

**Demonstração local.** `node --test example/catalog-capacity.test.mjs`, com Node.js 24 e zero dependências externas. O exemplo usa dados sintéticos e ilustra a regra de capacidade em memória.

---

**Luís Felipe Guimarães Isaías Carneiro** · [07Dev](https://07devpagerp.com.br) · [Autoria e uso](NOTICE.md)

Outros estudos · [NexoLumi CRM](https://github.com/luisfecarneiro-dev/nexolumi-engineering-study-case) · [Capivara Lanches](https://github.com/luisfecarneiro-dev/capivara-commerce-engineering-case-study) · [Take Burguer & João Gastrobar](https://github.com/luisfecarneiro-dev/take-joao-case-study) · [Olhar Sem Barreiras](https://github.com/luisfecarneiro-dev/olhar-sem-barreiras-case-study)
