# QA de Teste Funcional Assistido por IA

Prompt que transforma evidências de um teste funcional (prints, vídeo de execução real, requisitos e, opcionalmente, dados do banco) em documentação de QA padronizada.

## O que o prompt gera

| Entrega | Quando |
|---|---|
| **Documento prévio** | Na primeira análise, com User Story, requisitos (RF), cenários (CT) e evidências |
| **Checklist de conclusão** | Enquanto houver pendências |
| **Fluxograma do teste** | A cada versão do documento (`.png` e `.mmd`) |
| **Relatório final com veredito** | Quando todos os critérios de conclusão forem atendidos |
| **Relatório de achados** | Junto ao relatório final, se houver passo que falhou |

## Arquivos

```
prompt.md               # Prompt completo
modelo-solicitacao.md   # Formulário para preencher a cada teste + orientações de gravação
exemplos/               # Testes feitos com o prompt
README.md               # Este arquivo
```

## Veja um exemplo

**[Teste de caixa preta na busca do Airbnb](exemplos/busca-airbnb/README.md):** as três etapas do padrão, com documento prévio, relatório final com veredito e relatório de achados. É um exercício independente, sem vínculo com a empresa.

## Como usar

1. **Carregue o prompt.** Cole o conteúdo de `prompt.md` nas instruções de um projeto (recomendado para uso frequente) ou como primeira mensagem da conversa.
2. **Preencha o modelo.** Copie `modelo-solicitacao.md` e informe sistema, ambiente, sprint, cenário, passos e resultados esperados.
3. **Anexe as evidências**, na ordem dos passos.
4. **Receba o documento prévio e o checklist.** O checklist diz exatamente o que falta.
5. **Envie as pendências aos poucos.** O documento é atualizado sem renumerar RF e CT.
6. **Peça o relatório final** quando o checklist estiver completo.

### Exemplo de pedido

```
Sistema/portal: Sistema X
Ambiente: Homologação
Módulo/funcionalidade: cadastro de atendimento
Sprint (nome): tipo_arquivo
CENÁRIO: usuário cadastra novo atendimento com os campos obrigatórios preenchidos
PASSOS:
1. Abrir a tela de cadastro → Tela 1
2. Preencher e salvar → Tela 2
RESULTADO ESPERADO:
1. Formulário exibido
2. Mensagem de sucesso exibida
```

## Requisitos das evidências

- Prints ou vídeo da **execução real**; vídeos de treinamento ou demonstração não valem.
- No vídeo, a **URL deve estar visível** e a gravação deve ser contínua, sem edição.
- Passo sem imagem não recebe status "Passou".

## Como os achados são classificados

| Tipo | Significado | Reprova o cenário? |
|---|---|---|
| **Erro** | Defeito em funcionalidade nova ou em desenvolvimento | Sim |
| **Corretiva** | Algo que funcionava deixou de funcionar | Sim |
| **Evolutiva** | Melhoria ou capacidade nova | Não, gera ressalva |
| **Customização** | Necessidade específica de um cliente | Não, gera ressalva |

## Como adaptar a outro sistema

O prompt é genérico: não depende de empresa, produto ou banco de dados específico. Na maioria dos casos, basta preencher o modelo de solicitação. Para ajustar o padrão em si, edite no `prompt.md`:

| O que mudar | Onde |
|---|---|
| Pasta e organização dos arquivos | "Organização de arquivos", no início |
| Normas de compliance | Seção 1.1 |
| Técnicas de teste | Seção 1.2 |
| Status e critérios de veredito | Seção 1.3 |
| Estrutura dos relatórios | Seções 3 e 3.1 |
| Campos do formulário | Seção 4 (e `modelo-solicitacao.md`) |

## Limitações e cuidados

- **Dados pessoais:** use massa fictícia. O prompt manda mascarar dados reais no documento, mas o arquivo original enviado à LLM continua com eles. Verifique se você tem autorização antes de enviar evidências de clientes.
- **Recursos da ferramenta:** gerar `.docx` e `.png`, extrair quadros de vídeo e mascarar imagens exige uma LLM que execute código. Sem isso, a entrega é em Markdown e Mermaid.
- **Revisão humana:** confira status, classificações e severidades antes de distribuir o relatório.
- **Compliance:** a avaliação é um registro e não substitui parecer jurídico ou auditoria formal.
