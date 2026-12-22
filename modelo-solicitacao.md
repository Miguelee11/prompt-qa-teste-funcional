# Modelo de solicitação de teste

Copie o bloco, preencha e envie junto com as evidências. Campos sem resposta ficam como "Não informado" no documento. O nome da sprint é necessário para definir a pasta dos arquivos.

```
IDENTIFICAÇÃO
Sistema/portal: [ex.: Sistema X]
Versão/build: [ex.: v17.5]
Ambiente: [ ] Homologação  [ ] Produção  [ ] Outro: ____
Módulo/funcionalidade testada: [ex.: cadastro de atendimento]
Sprint (nome): [ex.: tipo_arquivo → pasta Sprint_tipo_arquivo]
Data da execução: [dd/mm/aaaa]
Executor: [nome]

CENÁRIO DE TESTE: [ex.: "Usuário cadastra novo atendimento com todos os campos obrigatórios preenchidos"]
PRÉ-CONDIÇÕES: [ex.: usuário autenticado com perfil X; atendimento não existe previamente]
MASSA DE DADOS: [dados usados no teste — fictícios]
REQUISITOS CONHECIDOS (se houver): [regras, US, critérios já definidos pelo negócio]

ESCOPO DE COMPLIANCE (marque apenas o que se aplica):
Obs.: a LGPD é aplicada automaticamente quando houver dado pessoal, mesmo sem marcação.
[ ] LGPD   [ ] GDPR   [ ] Marco Civil da Internet
[ ] ISO/IEC 25010   [ ] ISO/IEC 27001/27002   [ ] ISO/IEC 29119
[ ] PCI-DSS   [ ] SOX   [ ] Regulação financeira de resiliência (DORA / Res. CMN 4.893)
[ ] Checklist técnico geral (ACID / sanitização / SQL Injection)
[ ] Nenhum — avaliação puramente funcional

TÉCNICA(S) DE TESTE APLICADA(S):
[ ] Particionamento de equivalência   [ ] Análise de valor limite
[ ] Tabela de decisão   [ ] Transição de estado
[ ] Teste de caso de uso   [ ] Cobertura de decisão
[ ] Baseado na experiência: [ ] suposição de erro  [ ] exploração  [ ] checklist
[ ] Não informada — sugerir as mais adequadas
Detalhes por técnica (faixas, estados, itens do checklist, charter da exploração):
[...]

ORIGEM DAS EVIDÊNCIAS (sempre da tela do teste real):
[ ] Prints de execução real
[ ] Vídeo de execução real — arquivo(s): ____
    [ ] URL do navegador visível durante a gravação
    [ ] Gravação contínua, sem edições (sem cortes, aceleração ou montagem)

PASSOS EXECUTADOS (em ordem) — evidência de execução real é OBRIGATÓRIA em todos os passos:
1. [ação] → Tela 1 (anexa) ou vídeo [mm:ss aproximado]
2. [ação] → Tela 2 (anexa) ou vídeo [mm:ss aproximado]

RESULTADO ESPERADO POR PASSO:
1. [o que deveria acontecer]
2. [o que deveria acontecer]

EVIDÊNCIA DE BANCO (opcional):
[print da query ou resultado do SGBD]
```

## Orientações de gravação

- Gravar a janela do navegador com a barra de endereço (URL) sempre visível; de preferência, com o relógio do sistema visível.
- Um único trecho contínuo por cenário, sem cortes, pausas editadas, aceleração ou montagem; se errar, regravar do início.
- Permanecer 2 a 3 segundos em cada tela relevante e em mensagens de confirmação/erro.
- Rolar formulários longos devagar; gravar sem zoom reduzido, em resolução legível.
- Narração em áudio não é evidência: passos e resultados esperados vão por escrito, com o tempo aproximado (mm:ss).
- Usar massa de dados fictícia; se aparecer dado real, enviar o original sem editar (o mascaramento é feito pela regra 12) e guardá-lo como Confidencial.
