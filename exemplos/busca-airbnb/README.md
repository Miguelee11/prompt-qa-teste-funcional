# Exemplo: teste de caixa preta na busca do Airbnb

**DOCUMENTO PRÉVIO — PENDÊNCIAS EM ABERTO**

Exemplo real do que o [prompt de QA](../../prompt.md) gera. É um exercício independente de estudo, feito como visitante na área pública do site. Não é um trabalho para o Airbnb nem tem vínculo com a empresa.

## Entregas do teste

| Etapa | Documento | Resultado |
|---|---|---|
| 1. Documento prévio | Esta página | Pendências em aberto |
| 2. Relatório final | [PDF](relatorio-final/QA_Relatorio_Final_Busca_Airbnb.pdf) · [Word](relatorio-final/QA_Relatorio_Final_Busca_Airbnb.docx) | ❌ Reprovado: 6 cenários passaram e 3 falharam |
| 3. Relatório de achados | [PDF](relatorio-final/QA_Achados_Busca_Airbnb.pdf) · [Word](relatorio-final/QA_Achados_Busca_Airbnb.docx) | 1 Erro e 2 Evolutivas |
| Fluxograma final | [Imagem](relatorio-final/Fluxograma_Busca_Airbnb_Final.png) · [Mermaid](relatorio-final/Fluxograma_Busca_Airbnb_Final.mmd) | |

O texto abaixo mostra o documento prévio como foi emitido, antes de resolver as pendências.

> **Versão resumida.** O documento completo tem 28 prints. Aqui ficam 6, recortados para mostrar só a interface testada, sem fotos e anúncios de terceiros.

## 1. Identificação

| Item | Valor |
|---|---|
| Sistema | Airbnb (www.airbnb.com.br), versão não informada |
| Ambiente e perfil | Produção, área pública, visitante sem login |
| Funcionalidade | Busca de hospedagens: destino, datas, hóspedes e filtro de preço |
| Data | 22/12/2026 |
| Execução | Claude (IA), no navegador do autor deste repositório e a pedido dele |
| Técnicas | Caso de uso, partição de equivalência, valor limite e suposição de erro (sugeridas) |
| Cuidados | Nenhum login, reserva, mensagem ou teste de carga |

## 2. User Story

**Como** visitante, **quero** buscar hospedagens por destino, datas, hóspedes e preço, **para** encontrar opções que atendam à minha viagem (Hipótese).

## 3. Resultado

| CT | Cenário | Técnica | Resultado |
|---|---|---|---|
| CT01 | Busca com destino, datas e hóspedes válidos | Caso de uso | ✅ Passou |
| CT02 | Datas passadas, invertidas e iguais | Partição de equivalência; valor limite | ✅ Passou |
| CT03 | Limite inferior de hóspedes | Valor limite | ✅ Passou |
| CT04 | Limite superior de hóspedes | Valor limite | ✅ Passou |
| CT05 | Destino inexistente | Partição de equivalência | ❌ Falhou |
| CT06 | Filtro de preço com faixa válida | Partição de equivalência | ✅ Passou |
| CT07 | Preço mínimo maior que o máximo | Partição de equivalência | ❌ Falhou |
| CT08 | Dados inválidos na URL | Suposição de erro | ❌ Falhou |
| CT09 | Busca com todos os campos vazios | Suposição de erro | ⚠️ Não verificável pela evidência |

**Achados por tipo:** Erro: 1 | Corretiva: 0 | Evolutiva: 2 | Customização: 0

## 4. Requisitos

O Airbnb não forneceu especificação. Todos os requisitos foram **inferidos** e precisam de confirmação.

| ID | Requisito |
|---|---|
| RF01 | A busca mostra hospedagens do destino, período e número de hóspedes escolhidos |
| RF02 | O calendário não aceita data passada nem check-out igual ou anterior ao check-in |
| RF03 | Criança só pode ser incluída com ao menos 1 adulto |
| RF04 | O limite é de 16 hóspedes (adultos e crianças), 5 bebês e 5 animais |
| RF05 | Destino não encontrado é informado ao usuário |
| RF06 | O filtro de preço só mostra valores dentro da faixa |
| RF07 | Entrada corrigida pelo sistema é avisada ao usuário |
| RF08 | As regras da tela valem também para dados recebidos pela URL |
| RF09 | A busca vazia mostra uma sugestão ou pede o destino |

## 5. Cenários que falharam

### CT05 — Destino inexistente (RF05)

- **Entrada:** `azzxqwkjh 99999`
- **Resultado esperado:** aviso de que o destino não foi encontrado.
- **Resultado observado:** "Mais de mil acomodações dentro da área do mapa", com opções em vários países e nenhum aviso.
- **Classificação:** Evolutiva. A busca responde, mas falta o aviso.

![Tela 18: resultado para o destino inexistente](imagens/tela-18-destino-inexistente.png)

### CT07 — Preço mínimo maior que o máximo (RF07)

- **Entrada:** mínimo de R$ 3.000 e máximo de R$ 1.000.
- **Resultado esperado:** a faixa invertida é impedida e o usuário é avisado.
- **Resultado observado:** o máximo virou R$ 3.005 ao sair do campo, sem mensagem. O comportamento se repetiu em duas tentativas.
- **Classificação:** Evolutiva. O sistema evita a faixa inválida, mas troca o valor sem avisar.

| Antes: R$ 1.000 digitado | Depois: trocado para R$ 3.005 |
|---|---|
| ![Tela 21: máximo de 1000 digitado](imagens/tela-21-maximo-1000-digitado.png) | ![Tela 22: máximo trocado para 3005](imagens/tela-22-maximo-trocado-3005.png) |

### CT08 — 17 hóspedes pela URL (RF08)

- **Entrada:** link da busca com `adults=17`.
- **Resultado esperado:** o limite de 16 hóspedes também vale para o link.
- **Resultado observado:** a busca aceitou 17 hóspedes e mostrou 89 acomodações. No seletor, os números ficaram em vermelho, sem texto explicativo.
- **Classificação:** Erro. O limite da tela não é aplicado ao dado da URL.
- **No mesmo cenário:** datas passadas e invertidas na URL foram ignoradas, como esperado.

![Tela 25: busca aceita com 17 hóspedes](imagens/tela-25-url-com-17.png)

| Na tela: limite de 16 | Pelo link: 17 aceitos |
|---|---|
| ![Tela 14: botões bloqueados em 16](imagens/tela-14-limite-16-hospedes.png) | ![Tela 26: seletor com 17 adultos](imagens/tela-26-seletor-com-17.png) |

As três classificações têm incerteza, porque a regra do produto não é conhecida.

## 6. Demais cenários

| CT | O que foi observado |
|---|---|
| CT01 | Pirenópolis, 12 a 15/01/2027, 3 hóspedes. Resultado e URL iguais ao pedido |
| CT02 | A véspera não pôde ser escolhida; check-out anterior virou novo check-in; mesmo dia não formou período |
| CT03 | O contador não desceu de 0; incluir criança acrescentou 1 adulto |
| CT04 | Bloqueio em 16 hóspedes, 5 bebês e 5 animais |
| CT06 | De R$ 600 a R$ 1.500: os 24 preços da primeira página ficaram na faixa |
| CT09 | O 1º clique não reagiu em 7 segundos; o 2º abriu "Acomodações por perto". Precisa ser repetido |

## 7. Fluxograma

```mermaid
flowchart TD
  A([Início: visitante sem login<br/>Produção, 22/12/2026]) --> B[Abrir a página inicial<br/>Tela 1]
  B --> C{Destino informado?}
  C -- Válido: Pirenópolis --> D[CT01 Sugestão de destino<br/>Tela 2]
  C -- Inexistente --> E[CT05 Mais de mil resultados pelo mundo, sem aviso<br/>Telas 17 e 18<br/>Falhou: Evolutiva]
  C -- Vazio --> F[CT09 1º clique sem reação; 2º busca por perto<br/>Telas 27 e 28<br/>Não verificável]
  D --> G[CT02 Datas passadas e invertidas tratadas<br/>Telas 3 e 6 a 9]
  G --> H[CT03 Mínimo de hóspedes<br/>Telas 10 a 12]
  H --> I[CT04 Máximo 16, 5 bebês, 5 animais<br/>Telas 13 a 16]
  I --> J[CT01 Resultados iguais ao pedido<br/>Telas 4 e 5]
  J --> K{Filtro de preço}
  K -- 600 a 1.500 --> L[CT06 24 de 24 preços na faixa<br/>Telas 19 e 20]
  K -- Mínimo maior que máximo --> M[CT07 Máximo trocado por 3.005, sem aviso<br/>Telas 21 e 22<br/>Falhou: Evolutiva]
  J --> N{Dados inválidos na URL}
  N -- Datas --> O[CT08 Datas ignoradas: Qualquer semana<br/>Telas 23 e 24]
  N -- 17 hóspedes --> P[CT08 Busca aceita: 89 resultados<br/>Telas 25 e 26<br/>Falhou: Erro]
  E & F & L & M & O & P --> Z([Documento prévio: pendências em aberto])
  J -.-> R[Reserva e pagamento<br/>Fora do escopo]
  classDef ok fill:#D9F0E1,stroke:#1E7B45,color:#123
  classDef falha fill:#F9D9D9,stroke:#B3261E,color:#311
  classDef duvida fill:#FFF1C2,stroke:#A67C00,color:#321
  classDef fora fill:#EEE,stroke:#777,stroke-dasharray:5 5,color:#444
  class D,G,H,I,J,L,O ok
  class E,M,P falha
  class F duvida
  class R fora
```

## 8. Cobertura

| Técnica | Lacunas |
|---|---|
| Partição de equivalência | Destino com caracteres especiais; preço com letras, zero ou negativo |
| Valor limite | Data atual como check-in; última data do calendário; preço nos limites exatos |
| Caso de uso | Abrir anúncio, reservar e pagar |
| Suposição de erro | Sessão expirada, botão voltar, conexão lenta e celular |

## 9. Pendências para o relatório final

- [ ] Confirmar os requisitos RF01 a RF09 ou aceitá-los como premissa
- [ ] Repetir o CT09 ao menos 5 vezes, com a página já carregada
- [ ] Validar a classificação dos achados dos CT05, CT07 e CT08

**Veredito nesta etapa:** não emitido. O padrão não permite veredito com pendências em aberto.

**Como as pendências foram resolvidas, em 22/12/2026:** os requisitos foram aceitos como premissa do exercício, a classificação foi validada pelo solicitante e o CT09 funcionou em 5 de 5 repetições. Veja o [relatório final](relatorio-final/QA_Relatorio_Final_Busca_Airbnb.pdf).

---

O site pode mudar a qualquer momento. Os resultados valem para a data do teste.
