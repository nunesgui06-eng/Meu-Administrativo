# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-Prompt](01-Prompt) | Prompts adaptados para organizar e conferir dados de formulários administrativos |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão, checkpoints e modelo de delegação adaptado |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

### Minha Tarefa Real

Escolhi como atividade administrativa a organização de formulários de cadastro de pessoal. A rotina consiste em receber aproximadamente 10 a 30 formulários por dia, em PDF com texto selecionável ou em outros formatos digitais, e transferir as informações para uma planilha ou sistema administrativo.

Os campos que precisam ser organizados são nome, cargo, matrícula, data de incorporação e data de nascimento. Escolhi essa tarefa porque a transcrição manual é repetitiva, consome tempo e pode gerar erros de digitação, troca de informações ou omissão de dados. A IA pode apoiar a extração, a organização e a identificação de pendências, mantendo a conferência final sob responsabilidade humana.

### Meus Atalhos

Adaptei dois prompts para etapas diferentes da rotina. No primeiro, as instruções fixas definem os campos, o formato da planilha e do relatório e as regras de validação; a cada uso, mudam os formulários enviados. No segundo, a instrução fixa é comparar a planilha com os documentos originais; a cada conferência, mudam os arquivos e os registros analisados.

**Atalho 1 — Organizar dados de formulários administrativos**

Arquivo: [01-Prompt/Rotina Administrativa.md](01-Prompt/Rotina%20Administrativa.md)

```text
CONTEXTO
Recebo aproximadamente 10 a 30 formulários de cadastro por dia, em PDF com texto selecionável ou em outros formatos digitais. Os campos são: Nome, Cargo, Matrícula, Data de incorporação e Data de nascimento.

INSTRUÇÃO
Analise os documentos enviados e extraia os dados de cada formulário, mantendo uma linha por formulário. Verifique campos obrigatórios, datas incorretas ou impossíveis, zeros à esquerda das matrículas e possíveis trocas de informações entre documentos. Não complete dados ausentes por suposição nem corrija dados duvidosos sem autorização.

OBJETIVO
Facilitar a organização e a transferência dos dados para uma planilha ou sistema administrativo, reduzindo erros de digitação e identificando informações ausentes ou inconsistentes. Todos os registros devem ser conferidos por uma pessoa responsável antes do uso.

FORMATO
Entregue:
1. Uma planilha Excel (.xlsx) com as colunas Nome, Cargo, Matrícula, Data de incorporação, Data de nascimento, Situação do cadastro e Observações. Use DD/MM/AAAA nas datas e formate Matrícula como texto para preservar zeros à esquerda. Classifique os registros como Completo, Com informação ausente ou Com inconsistência.
2. Um relatório PDF (.pdf) com o total de formulários analisados, cadastros completos, cadastros com informações ausentes, inconsistências ou dados inválidos e pendências para conferência humana.

LIMITES E CONFERÊNCIA
Não invente informações, não corrija dados por conta própria e não exclua registros com problemas. Informe se algum documento não puder ser lido ou se não for possível gerar um arquivo. Antes de concluir, confira se a quantidade de linhas corresponde à quantidade de formulários e se os totais do relatório correspondem à classificação dos registros.
```

**Atalho 2 — Conferir dados de formulários administrativos**

Arquivo: [01-Prompt/Conferência de Dados.md](01-Prompt/Confer%C3%AAncia%20de%20Dados.md)

```text
CONTEXTO
Tenho uma planilha elaborada a partir de formulários de cadastro e acesso aos documentos originais. Os campos são Nome, Cargo, Matrícula, Data de incorporação e Data de nascimento.

INSTRUÇÃO
Compare cada registro da planilha com o respectivo formulário original. Confira nomes, cargos, matrículas (inclusive zeros à esquerda) e datas. Identifique campos ausentes, divergências, erros de digitação e formulários sem correspondência na planilha.

OBJETIVO
Identificar erros de transcrição e verificar se os dados da planilha correspondem aos documentos originais antes de serem utilizados.

FORMATO
Apresente uma tabela com identificação do formulário, campo conferido, informação do documento original, informação da planilha, resultado da conferência e observação ou pendência. Ao final, informe quantos registros foram conferidos, quantos não apresentam divergências, quantos apresentam divergências e quantos dependem de análise humana.

LIMITES
Não altere os documentos originais nem corrija a planilha automaticamente. Não escolha uma informação como correta quando houver divergência. Aponte o problema e informe se algum documento ou campo não puder ser comparado.
```

### Minha Delegação

Preparei a delegação com base no template `02-templates/03-delegacao.md` e a registrei em [05-delegacao-e-automacao/03-delegacao-organizacao-formularios.md](05-delegacao-e-automacao/03-delegacao-organizacao-formularios.md).

```text
OBJETIVO
Analisar cinco registros fictícios de cadastro administrativo, extrair as informações e organizar os dados em uma planilha Excel e em um relatório administrativo PDF.

CONTEXTO
Os registros representam formulários de cadastro com Nome, Cargo, Matrícula, Data de incorporação e Data de nascimento. O teste utiliza cinco registros fictícios, sem dados pessoais reais.

RECURSOS
Cinco registros fictícios fornecidos na conversa, o prompt de organização, o prompt de conferência e recursos disponíveis para organizar dados e gerar arquivos Excel e PDF.

LIMITES
Não inventar informações, não corrigir dados duvidosos sem autorização, preservar zeros à esquerda, identificar campos ausentes e datas inválidas, não excluir registros com pendências, não inserir dados em sistemas e exigir conferência humana antes da utilização.

SUCESSO
Entregar uma planilha Excel com os cinco registros e as pendências identificadas; um relatório PDF com o resumo; a relação de dados ausentes ou inconsistentes; e a conferência dos totais entre formulários, planilha e relatório.

Antes de começar, apresente um plano de execução e aguarde autorização.
```

### O Plano da IA

A IA apresentou um plano com cinco etapas: analisar os cinco registros fictícios; organizar os dados em uma tabela, preservando os zeros à esquerda; identificar campos ausentes e datas inválidas; preparar a planilha Excel e o relatório PDF; e conferir os totais e as classificações.

Antes de autorizar, confirmei que o teste seria feito somente com dados fictícios e reforcei que nenhuma informação deveria ser inventada ou corrigida sem autorização. Também ficou definido que os resultados precisariam de conferência humana antes de qualquer utilização.

**Registro visual:** inserir aqui uma captura de tela da resposta da IA com o plano apresentado antes da autorização.

### O Resultado

A análise dos cinco registros fictícios foi realizada e os dados foram organizados em uma tabela para transferência ao Excel. Foram identificados dois cadastros completos, dois com informações ausentes e um com inconsistência. Três registros precisam de conferência humana.

**Resumo da análise**

| Indicador | Quantidade |
|---|---:|
| Formulários analisados | 5 |
| Cadastros completos | 2 |
| Cadastros com informações ausentes | 2 |
| Cadastros com inconsistências ou dados inválidos | 1 |
| Registros que exigem conferência humana | 3 |

**Pendências identificadas**

- **Formulário 002 — Maria Santos:** data de nascimento não informada.
- **Formulário 004 — Ana Costa:** matrícula não informada.
- **Formulário 005 — Carlos Souza:** data de incorporação informada como `32/13/2021`, uma data inválida. O valor foi preservado, sem correção automática.

**Conferência**

Os cinco registros foram mantidos. As matrículas foram representadas como texto para preservar os zeros à esquerda; os campos ausentes permaneceram em branco; e a data inválida foi mantida exatamente como informada. A soma das classificações confere com o total: 2 completos + 2 com informação ausente + 1 com inconsistência = 5 registros.

**Limitação e arquivos**

O teste foi realizado com dados fictícios apresentados em texto na conversa. Não houve leitura ou extração de PDFs reais. O conteúdo da planilha e do relatório foi preparado para transferência manual, mas os arquivos `.xlsx` e `.pdf` não foram gerados nesta execução, devido à indisponibilidade temporária da ferramenta de geração de arquivos. Portanto, não afirmo que esses arquivos foram produzidos.

O resultado demonstra a organização e a conferência lógica dos dados fornecidos, mas ainda não comprova o processamento de documentos PDF reais.

### Como Foi para Você

Esta foi minha primeira experiência realizando uma tarefa tão aprofundada com ferramentas de IA, e fiquei impressionado com o quanto elas podem contribuir para melhorar meu trabalho e até mesmo minha vida pessoal.

Ao mesmo tempo, percebi que ainda tenho muito a aprender. Nunca havia utilizado o GitHub, e essa foi uma das partes mais difíceis do projeto, pois tive dificuldade para entender e me localizar na plataforma. A IA me ajudou bastante durante esse processo, mas também precisei estudar e buscar conhecimento para conseguir avançar.

Ao final do projeto, tive uma limitação relacionada à ferramenta utilizada para gerar os arquivos Excel e PDF, devido ao limite de uso disponível. Apesar disso, consegui realizar a análise dos dados fictícios e documentar os resultados.

Pretendo continuar estudando e me aprimorando por meio de novos cursos e experiências nessa área, pois percebi que a inteligência artificial ainda tem muito a oferecer e pode abrir diversas oportunidades.
