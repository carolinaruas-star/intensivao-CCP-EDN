# Resumo Aula 4 — Revisão Final AWS Cloud Practitioner (CLF-C02)

Foco principal no **Domínio 4 (Cobrança, Preços e Suporte)**, modelos de compra de instâncias **Amazon EC2** e classes de armazenamento **Amazon S3**, além de dicas estratégicas para o dia do exame.

---

## 1. Errata da Aula Anterior: Redução de Volume EBS
* **É possível reduzir o tamanho de um volume EBS?** Diretamente não, mas é possível realizar o procedimento em etapas:
  1. Criar um novo volume EBS com o tamanho menor desejado (ex: de 150 GB para 100 GB).
  2. Anexar o novo volume à mesma instância EC2.
  3. Montar o volume no sistema operacional e sincronizar os dados do volume antigo para o novo.
  4. Desmontar, desanexar e excluir o volume original maior.

---

## 2. AWS Free Tier (Nível Gratuito)
A AWS divide suas ofertas gratuitas em três categorias principais (atenção às palavras-chave na prova):

1. **Testes Gratuitos (Free Trials):** Ofertas de curto prazo (ex: 30 ou 60 dias). O prazo começa a contar **a partir do momento em que você ativa o serviço específico**.
2. **Créditos Iniciais / 12 Meses Gratuitos:** Modelo para novos clientes (substituição gradual do modelo tradicional de 12 meses por créditos iniciais de até US$ 200 válidos de 6 a 12 meses para experimentação).
3. **Sempre Gratuito (Always Free):** Ofertas que **nunca expiram** e valem para todos os clientes (novos e antigos), respeitando um **limite mensal** (ex: 1 milhão de requisições no AWS Lambda, 25 GB de armazenamento no DynamoDB).

---

## 3. Planos de Suporte AWS (AWS Support Plans)
> **Nota de Exame:** A prova CLF-C02 cobra a estrutura clássica dos 5 planos (embora a AWS esteja introduzindo novos planos que substituirão os antigos definitivamente em 2027).

| Recurso / Benefício | Basic | Developer | Business | Enterprise On-Ramp | Enterprise |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Indicação** | Iniciantes / Testes | Experimentação | **Produção** | Cargas Críticas | **Missão Crítica** |
| **Abertura de Tickets** | Não ("nem água") | 1 contato | Múltiplos contatos (24x7) | Múltiplos contatos (24x7) | Múltiplos contatos (24x7) |
| **Trusted Advisor** | Básico (7 verificações) | Básico | **Completo** | **Completo** | **Completo** |
| **SLA (Tempo de Resposta)** | Não possui | < 12h / < 24h | **< 60 min** (crítico) | **< 30 min** (crítico) | **< 15 min** (crítico) |
| **Suporte a Terceiros** | Não | Não | Sim | Sim | Sim |
| **Concierge & Revisão de Arquitetura** | Não | Não | Não | Sim | Sim |
| **TAM (Gerente Técnico de Contas)** | Não | Não | Não | Sim (**Parceiro** / "Terceirizado") | Sim (**Dedicado AWS** / "CLT") |

### Dicas Rápidas de Prova (Suporte e Segurança):
* **Trusted Advisor Completo pelo menor custo:** `Business Support`.
* **Carga de trabalho em Produção pelo menor custo:** `Business Support`.
* **Acesso ao TAM:** Apenas `Enterprise On-Ramp` e `Enterprise`.
* **AWS DRT (DDoS Response Team):** Exige o **AWS Shield Advanced** (não basta apenas ter o plano Business Support).

---

## 4. Ferramentas de Gestão de Custos

* **AWS Budgets (Orçamentos):**
  * **Palavras-chave:** Definir orçamento, **alertas** de custo, uso ou cobertura, limites excedidos.
  * Envia notificações (via e-mail ou Amazon SNS) quando os gastos reais ou previstos atingem porcentagens definidas (ex: 20%, 50%, 80%).
* **AWS Cost Explorer:**
  * **Palavras-chave:** **Visualizar, entender e gerenciar** custos e uso **ao longo do tempo**, padrões históricos, projeções futuras e recomendações visuais de redimensionamento (*right-sizing*). Permite exportar relatórios em CSV.
* **AWS Pricing Calculator:**
  * **Palavras-chave:** **Estimativa**, simulação de arquitetura antes da migração, planejamento financeiro, cálculo de TCO (Custo Total de Propriedade) previsto. Não exige conta AWS para ser acessado.
* **AWS Cost and Usage Report (CUR):**
  * Relatório mais detalhado de faturamento (como uma fatura detalhada de cartão de crédito com dia, hora, serviço e tags).

---

## 5. Modelos de Compra do Amazon EC2 (Launch Types)
Todos os descontos dos modelos abaixo são calculados em comparação com o modelo **Sob Demanda**.

1. **Sob Demanda (On-Demand):**
   * **Características:** Sem compromisso, sem pagamento adiantado (*pay-as-you-go*). Mais caro a longo prazo.
   * **Cobrança:** Por segundo (mínimo de 60 segundos) para instâncias Linux; por hora para instâncias Windows (devido ao licenciamento).
   * **Caso de uso:** Curto prazo, testes, validações, picos imprevisíveis que não podem ser interrompidos.
2. **Instâncias Reservadas (Reserved Instances - RI):**
   * **Características:** Compromisso de **1 ou 3 anos** com desconto de até 72%.
   * **Modos de pagamento:** *NURI* (No Upfront - sem entrada), *PURI* (Partial Upfront - entrada parcial) e *AURI* (All Upfront - tudo adiantado, maior desconto).
   * **Caso de uso:** Cargas de trabalho previsíveis, estado constante, bancos de dados em produção.
3. **Savings Plans:**
   * **Características:** Compromisso de gasto por hora ($/hora) por **1 ou 3 anos**. Mais flexível que as Instâncias Reservadas (aplica desconto independente de família, tamanho ou região da instância).
   * **Caso de uso:** Cargas de longa duração (24/7) que exigem flexibilidade de arquitetura.
4. **Instâncias Spot:**
   * **Características:** Usa capacidade ociosa da AWS com desconto de até 90%. A AWS pode retomar a instância com aviso prévio de 2 minutos se precisar da capacidade de volta.
   * **Caso de uso:** Cargas de trabalho **tolerantes a falhas**, **sem estado (stateless)**, processamento em lote (*batch*), análise de dados que podem recomeçar do zero.
5. **Hosts Dedicados (Dedicated Hosts):**
   * **Características:** Servidor físico exclusivo para sua empresa. Visibilidade de soquetes e núcleos físicos.
   * **Caso de uso:** Requisitos estritos de **conformidade (compliance)** e aproveitamento de licenças de software existentes vinculadas a hardware físico (BYOL - ex: Microsoft SQL Server).

---

## 6. Amazon S3 (Simple Storage Service)
Serviço gerenciado de armazenamento de objetos com durabilidade de **99,999999999% (11 noves)**.

* **Estrutura:**
  * **Buckets:** Contêineres onde os objetos são guardados (nomes únicos globalmente; bloqueados para acesso público por padrão).
  * **Objetos:** Os arquivos em si + metadados.
  * **Prefixos:** O que visualmente parecem "subpastas" no console, mas na arquitetura do S3 fazem parte do nome/caminho da chave do objeto.
* **Upload e Tamanho:**
  * Tamanho máximo de um objeto: até 5 TB (na documentação antiga/guia CLF-C02) / 50 TB (atualização recente da AWS).
  * Objetos maiores que **5 GB** exigem **Multipart Upload** (recomendado a partir de 100 MB).
* **Versionamento:** Vem **desabilitado por padrão**. Deve ser ativado no bucket para proteger contra exclusões acidentais e permitir restaurar versões anteriores.
* **AWS Storage Gateway:** Serviço híbrido que conecta armazenamento local (*on-premises*) ao armazenamento em nuvem (S3).

### Classes de Armazenamento S3 (Do mais quente/caro ao mais frio/barato)
1. **S3 Standard:** Uso geral e acesso frequente (classe padrão).
2. **S3 Intelligent-Tiering:** Move os objetos automaticamente entre camadas de acesso frequente e infrequente conforme o padrão de uso muda (ideal para **padrões de acesso desconhecidos ou imprevisíveis**). Cobra uma pequena taxa de monitoramento.
3. **S3 Standard-IA (Infrequent Access):** Dados acessados com pouca frequência, mas que exigem recuperação imediata (milissegundos).
4. **S3 One Zone-IA:** Igual ao Standard-IA, mas armazenado em apenas **uma Zona de Disponibilidade**. Mais barato, indicado para dados secundários ou que **podem ser recriados/regenerados** facilmente caso ocorra perda.
5. **S3 Glacier Instant Retrieval:** Arquivamento de longo prazo com recuperação imediata (milissegundos) — ex: imagens médicas ou arquivos acessados uma vez por trimestre.
6. **S3 Glacier Flexible Retrieval:** Arquivamento com recuperação de **minutos a horas** (ex: auditorias anuais).
7. **S3 Glacier Deep Archive:** Classe mais barata de todas. Arquivamento de longuíssimo prazo (ex: retenção fiscal/legal de 5 a 10 anos) com tempo de recuperação de **12 a 48 horas**.

> **Políticas de Ciclo de Vida (Lifecycle Policies):** Regras configuradas para transicionar objetos automaticamente para classes mais baratas (ex: após 30 ou 90 dias) ou excluí-los após o prazo legal (ex: 5 anos).

---

## 7. Dicas Estratégicas para o Dia da Prova
* **Escolha do Idioma:** Ao agendar a prova online, escolha o idioma do fiscal (*proctor* — geralmente inglês ou espanhol) e, na etapa seguinte, escolha **Português** como idioma do exame.
* **Botão "English":** Fazendo a prova em português, haverá um botão no canto superior esquerdo chamado `English` que permite visualizar a questão original caso alguma tradução pareça confusa (ex: *AWS Budgets* traduzido como *AWS Orçamentos*).
* **Leitura Completa:** Controle a ansiedade com o cronômetro. Leia a pergunta até o final procurando palavras-chave em caixa alta (como **MENOR CUSTO** ou **MAIS ECONÔMICA**) e verifique se o cenário exige tolerância a falhas ou estado constante.