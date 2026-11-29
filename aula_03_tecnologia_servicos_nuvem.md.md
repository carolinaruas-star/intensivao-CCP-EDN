# ⚙️ Intensivão AWS Certified Cloud Practitioner (CLF-C02) — Aula 3

* **Programa:** Escola da Nuvem — Intensivão CCP (4 dias)
* **Instrutor:** Anderson Buquer (turma BRSAO-263 presente)
* **Apoio no Chat:** Emile (`@edn interno`)
* **Foco da Aula:** Domínio 3 — Tecnologia e Serviços da Nuvem (**34% da prova**)

> **Nota sobre terminologia:** Na transcrição automática do YouTube, alguns nomes em inglês sofreram alterações fonéticas (ex.: "auto scale/auto esquerdo" para Auto Scaling Group, "Binstalk/Bem-estar" para Elastic Beanstalk, "Lâm/Lâmpada" para AWS Lambda, "EBS/CBS" para Amazon EBS, "Instance Store/Estância História" para Instance Store, "Roy/Road 53" para Route 53, "Reciclo/Mais círculo" para MySQL, "Post Grecle" para PostgreSQL, "Dime DB" para DynamoDB, "Iamo/Edit" para YAML). Neste resumo, todos os termos estão registrados com a **grafia oficial da AWS** para que você estude sem risco de confusão no exame.

---

## 📑 Sumário

1. [Recapitulação: Temas Certeiros no Exame](#1-recapitulação-temas-certeiros-no-exame)
2. [Amazon EC2 Auto Scaling (Auto Scaling Group)](#2-amazon-ec2-auto-scaling-auto-scaling-group)
3. [AWS Elastic Beanstalk](#3-aws-elastic-beanstalk)
4. [AWS Lambda](#4-aws-lambda)
5. [Armazenamento para EC2: Amazon EBS vs. Instance Store](#5-armazenamento-para-ec2-amazon-ebs-vs-instance-store)
6. [Família AWS Snow e Transferência de Dados](#6-família-aws-snow-e-transferência-de-dados)
7. [Redes e Conectividade: Amazon VPC, VPN e Direct Connect](#7-redes-e-conectividade-amazon-vpc-vpn-e-direct-connect)
8. [DNS e Entrega de Conteúdo: Amazon Route 53 e Amazon CloudFront](#8-dns-e-entrega-de-conteúdo-amazon-route-53-e-amazon-cloudfront)
9. [Balanceamento de Carga: Elastic Load Balancing (ELB)](#9-balanceamento-de-carga-elastic-load-balancing-elb)
10. [Bancos de Dados: Amazon RDS, Amazon Aurora e Amazon DynamoDB](#10-bancos-de-dados-amazon-rds-amazon-aurora-e-amazon-dynamodb)
11. [Infraestrutura como Código (IaC): AWS CloudFormation](#11-infraestrutura-como-código-iac-aws-cloudformation)
12. [Questões de Fixação Resolvidas na Aula](#12-questões-de-fixação-resolvidas-na-aula)

---

## 1. Recapitulação: Temas Certeiros no Exame

Antes de entrar no Domínio 3, o instrutor reforçou os pilares e serviços *core* que têm presença garantida na prova **CLF-C02** (sempre alinhados ao *Exam Guide* oficial):

* **Frameworks e Conceitos Fundamentais:** AWS Well-Architected Framework (6 pilares), AWS Cloud Adoption Framework (CAF — 6 perspectivas), 6 vantagens de migrar para a nuvem, Modelo de Responsabilidade Compartilhada e Infraestrutura Global (Regiões, Zonas de Disponibilidade e Pontos de Presença).
* **Modelos de Serviço:** Diferença prática entre **IaaS** (ex.: banco de dados instalado pelo cliente dentro de uma EC2), **PaaS** (ex.: Amazon RDS, Elastic Beanstalk) e **SaaS**.
* **Serviços *Core*:** Amazon EC2, Amazon S3, Amazon RDS, Amazon Aurora, Amazon DynamoDB, AWS Config, AWS CloudWatch, AWS CloudTrail, AWS Organizations, AWS Trusted Advisor e Planos de Suporte AWS.

---

## 2. Amazon EC2 Auto Scaling (*Auto Scaling Group*)

### O que é?
* Serviço de **escalabilidade automatizada** que adiciona ou remove instâncias **Amazon EC2** automaticamente de acordo com a demanda da aplicação (ex.: picos repentinos de acesso na *Black Friday* e redução na madrugada seguinte).
* **Scale Out (Escalar para fora):** Adiciona novas instâncias EC2 quando a demanda aumenta.
* **Scale In (Escalar para dentro):** Remove instâncias EC2 ociosas quando a demanda cai, garantindo **otimização e redução de custos**.

### Parâmetros de Capacidade
Ao configurar um *Auto Scaling Group*, o administrador define três parâmetros:
1. **Capacidade Mínima (*Minimum Capacity*):** Quantidade mínima de instâncias que o grupo sempre manterá em execução.
2. **Capacidade Desejada (*Desired Capacity*):** Quantidade ideal de instâncias com a qual o ambiente inicia e opera em condições normais.
3. **Capacidade Máxima (*Maximum Capacity*):** Limite máximo de instâncias que podem ser criadas durante picos de demanda.

### Health Check e Integrações
* **Health Check (Verificação de Integridade):** Por padrão, verifica a saúde das instâncias a cada **300 segundos (5 minutos)** (intervalo configurável). Se detectar uma instância não saudável (*unhealthy*), o Auto Scaling encerra essa máquina e sobe automaticamente uma nova instância saudável (*healthy*), mantendo a alta disponibilidade entre Zonas de Disponibilidade.
* **Integração com CloudWatch e ELB:** Trabalha em conjunto com o **Amazon CloudWatch** (que monitora métricas como CPU e dispara alarmes para escalar) e com o **Elastic Load Balancing (ELB)** (que distribui o tráfego uniformemente entre todas as instâncias ativas).
* **Custo:** O serviço Auto Scaling é **100% gratuito**; você paga apenas pelos recursos subjacentes que ele provisionar (instâncias EC2, volumes EBS, etc.).

---

## 3. AWS Elastic Beanstalk

### O que é?
* Serviço gerenciado classificado como **PaaS (*Platform as a Service*)**, criado para facilitar a implantação, o gerenciamento e o escalonamento de aplicações web sem que o desenvolvedor precise configurar manualmente a infraestrutura.

### Como funciona na prática?
* O desenvolvedor foca **100% no código** (suporta Java, .NET, PHP, Node.js, Python, Ruby, Go e Docker).
* Basta fazer o upload do pacote de código (diretamente se for menor que 500 MB ou apontando para um objeto no **Amazon S3**) e gerenciar o versionamento (ex.: `v1.0`, `v1.1`, `v2.0`).
* Automaticamente, o Elastic Beanstalk provisiona, configura e gerencia toda a infraestrutura necessária: instâncias **EC2**, **Auto Scaling Group**, **Elastic Load Balancing**, implantação **Multi-AZ** e monitoramento com **Amazon CloudWatch**.
* **Custo:** O serviço Elastic Beanstalk é **gratuito**; paga-se apenas pelos recursos AWS provisionados por baixo dele.

> ⚠️ **Pegadinha clássica de prova:** Não confunda **AWS Elastic Beanstalk** (implanta e gerencia **aplicações** — PaaS) com **AWS CloudFormation** (provisiona e replica **infraestrutura como código** — IaC).

---

## 4. AWS Lambda

### O que é?
* Serviço de computação **Serverless** (sem servidor para o cliente provisionar, configurar ou gerenciar). Permite executar trechos de código (funções) em resposta a eventos ou chamadas.

### Características e Cobrança
* **Modelo de pagamento (*Pay-as-you-go*):** Você paga apenas pelo **número de solicitações (invocações)** e pelo **tempo de duração** (medido em milissegundos) em que seu código está efetivamente em execução. Quando não há execuções, o custo de computação é zero.
* **Linguagens suportadas:** Python, Node.js, Java, C#, PowerShell, Go, Ruby, entre outras.
* **Ajuste de recursos:** Permite configurar a quantidade de memória e o tempo limite de execução da função.
* **Tempo máximo de execução:** Na referência oficial da prova **CLF-C02**, o limite máximo de execução de uma função Lambda é de **15 minutos** por invocação.

---

## 5. Armazenamento para EC2: Amazon EBS vs. Instance Store

| Característica | **Amazon EBS (*Elastic Block Store*)** | **EC2 Instance Store (Armazenamento de Instância)** |
| :--- | :--- | :--- |
| **Tipo de Armazenamento** | Armazenamento em **blocos persistentes** (anexado via rede à EC2). | Armazenamento em **blocos efêmeros / temporários** (anexado fisicamente ao servidor host). |
| **Persistência dos Dados** | **Persistente:** Os dados permanecem intactos mesmo se a instância EC2 for parada (*Stop*), reiniciada ou excluída (pode ser desanexado e conectado a outra EC2 na mesma AZ). | **Não persistente (Volátil):** Os dados são **perdidos** se a instância for parada, hibernada ou encerrada. |
| **Casos de Uso Ideais** | Sistemas operacionais convidados, bancos de dados e aplicações que exigem persistência. | Cache, buffers, dados temporários e aplicações extremamente sensíveis à latência. |
| **Escopo e Disponibilidade** | Vinculado a uma **Zona de Disponibilidade (AZ)** específica (replicado automaticamente dentro da AZ). | Vinculado fisicamente ao hardware onde a instância roda (nem toda família EC2 suporta). |

### Detalhes Importantes sobre o Amazon EBS
* **Tipos de Volumes EBS:**
  * **SSD (Estado Sólido):**
    * *Uso Geral (`gp2`, `gp3`):* Equilíbrio entre preço e desempenho para a maioria das cargas de trabalho.
    * *Provisioned IOPS (`io1`, `io2`, `io2 Block Express`):* Altíssima taxa de entrada e saída por segundo (IOPS) e baixa latência; são os mais caros e indicados para bancos de dados críticos.
  * **HDD (Discos Mecânicos):**
    * *Throughput Optimized HDD (`st1`):* Otimizado para cargas com alto volume de transferência **sequencial**.
    * *Cold HDD (`sc1`):* Menor custo, voltado para dados acessados com pouca frequência (ex.: backups frios).
* **Cobrança e Redimensionamento (*On-the-fly*):** Você paga pela capacidade **provisionada** (ex.: se provisionou 500 GB e usa 200 GB, paga pelos 500 GB). É possível aumentar tamanho e alterar tipo/desempenho *on-the-fly* em minutos.
* **Snapshots (*Point-in-time*):** Cópias de segurança pontuais (manuais ou automáticas) armazenadas no Amazon S3 nos bastidores. Permitem criar novos volumes EBS (inclusive para migrar dados para um volume de tamanho menor) e suportam criptografia em repouso.

---

## 6. Família AWS Snow e Transferência de Dados

Dispositivos físicos desenvolvidos pela AWS para coletar, processar na borda (*edge computing*) e transferir grandes volumes de dados quando a conexão de internet é lenta, cara ou inexistente:

* **AWS Snowcone:** Dispositivo pequeno (~4 kg), robusto/blindado e resistente, ideal para locais inóspitos e computação de borda *(descontinuado)*.
* **AWS Snowball:** Dispositivo portátil (versões otimizadas para armazenamento ou computação) enviado pela AWS ao cliente para carga local de dados e devolução *(com encerramento/descontinuação prevista)*.
* **AWS Snowmobile:** Caminhão-contêiner para transferência em escala de exabytes *(nunca operou no Brasil e foi descontinuado)*.
* **Alternativa online via rede:** **AWS DataSync**, serviço gerenciado que automatiza e acelera a transferência de dados entre armazenamento *on-premises* e serviços da AWS pela internet/rede dedicada.

---

## 7. Redes e Conectividade: Amazon VPC, VPN e Direct Connect

### Amazon VPC (*Virtual Private Cloud*)
* É uma **rede virtual logicamente isolada** na Nuvem AWS onde você tem controle total sobre o ambiente de rede: blocos de endereçamento IP (CIDR, ex.: `/16`), segmentação em **sub-redes públicas e privadas** (ex.: `/24`), tabelas de rotas e camadas de segurança.

### Componentes Essenciais da VPC
* **Internet Gateway (IGW):** O "porteiro" da VPC; permite a comunicação bidirecional entre recursos em sub-redes públicas e a internet.
* **NAT Gateway:** Posicionado na sub-rede pública, permite que recursos em **sub-redes privadas** (como um banco de dados ou instância interna) iniciem conexões de saída para a internet (ex.: baixar atualizações do SO) sem ficarem expostos a conexões externas de entrada.
* **Tabelas de Roteamento (*Route Tables*):** Definem as regras/caminhos para onde o tráfego de rede deve ser direcionado dentro e fora da VPC.
* **Security Groups vs. Network ACLs (NACLs):**
  * **Security Group:** Firewall virtual que atua **a nível de instância / recurso** (ex.: EC2, RDS).
  * **Network ACL (NACL):** Firewall virtual que atua **a nível de sub-rede** (pública ou privada).
* **VPC Endpoints / AWS PrivateLink:** Permitem acessar serviços e aplicações de forma privada pela rede interna da AWS, sem passar pela internet pública.

### Conectando VPCs e Ambientes Híbridos (*On-Premises* ↔ AWS)
* **VPC Peering:** Conexão de rede privada direta entre **duas VPCs** (não transitiva).
* **AWS Transit Gateway:** Hub central que interconecta **milhares de VPCs** e redes *on-premises* de forma centralizada e escalável.
* **AWS Site-to-Site VPN:** Conexão criptografada sobre a internet pública utilizando tunelamento **IPsec** entre o data center local (*on-premises*) e a AWS.
* **AWS Direct Connect:** Conexão de rede física dedicada (**fibra óptica**) de alta velocidade e baixa latência entre o ambiente *on-premises* e a AWS, sem trafegar pela internet pública.

---

## 8. DNS e Entrega de Conteúdo: Amazon Route 53 e Amazon CloudFront

### Amazon Route 53
* Serviço de **DNS (*Domain Name System*)** altamente disponível e escalável (o número 53 faz referência à porta padrão do DNS), que traduz nomes de domínio amigáveis (ex.: `www.exemplo.com`) em endereços IP. Também permite registrar domínios e realizar verificações de integridade (*health checks*).
* **Principais Tipos de Registro:**
  * `A`: Mapeia domínio para endereço **IPv4**.
  * `AAAA`: Mapeia domínio para endereço **IPv6**.
  * `CNAME`: Mapeia um nome de host para outro nome de host (*hostname* para *hostname*).
  * `Alias`: Recurso específico da AWS que aponta o domínio diretamente para serviços AWS (como ELB, CloudFront ou S3).
* **Políticas de Roteamento (Muito cobradas no exame!):**
  1. **Roteamento Simples (*Simple*):** Direciona o tráfego para um único recurso sem critérios especiais *(não possui health check)*.
  2. **Roteamento Ponderado (*Weighted*):** Distribui o tráfego entre múltiplos recursos com base em **pesos/percentuais** definidos (ex.: 80% para a versão estável e 20% para a nova versão) *(não possui health check)*.
  3. **Baseado em Latência (*Latency-based*):** Direciona o usuário para a Região AWS que oferece a **menor latência** no momento da requisição.
  4. **Failover:** Roteamento de contingência (ativo-passivo): envia tráfego ao recurso primário e, caso o *health check* detecte falha, redireciona automaticamente para o recurso secundário (*standby*).
  5. **Geolocalização (*Geolocation*):** Roteia o tráfego com base na **localização geográfica de origem** dos usuários (ex.: país ou continente).
  6. **Geoproximidade (*Geoproximity*):** Roteia com base na **proximidade física** entre os usuários e os recursos (permitindo ajustar áreas de alcance via *bias*).
  7. **Resposta de Múltiplos Valores (*Multivalue Answer*):** Retorna até **8 endereços IP saudáveis** em resposta a consultas DNS.

### Amazon CloudFront
* Serviço de **CDN (*Content Delivery Network* — Rede de Entrega de Conteúdo)** que distribui conteúdos estáticos e dinâmicos (vídeos, imagens, sites, arquivos, APIs) globalmente utilizando os **Pontos de Presença (*Edge Locations*)**.
* **Como funciona:** Quando um usuário solicita um conteúdo, o CloudFront busca no *Edge Location* mais próximo. Se o arquivo estiver em **cache**, é entregue imediatamente com baixíssima latência; se não estiver (ou se o cache expirou), o CloudFront busca na **origem (*Origin*)** (como um bucket S3 ou instância EC2), armazena em cache no *Edge Location* e entrega ao usuário.
* **Integrações de Segurança:** Trabalha junto ao **AWS Shield**, **AWS WAF** e **AWS Certificate Manager (ACM)** (gerenciamento de certificados SSL/TLS para tráfego HTTPS).

---

## 9. Balanceamento de Carga: Elastic Load Balancing (ELB)

* Distribui automaticamente o tráfego de entrada entre múltiplos destinos saudáveis (instâncias EC2, contêineres, endereços IP), evitando sobrecarga em um único servidor e aumentando a disponibilidade e tolerância a falhas.

| Tipo de Load Balancer | Camada (Modelo OSI) | Protocolos / Características Principais |
| :--- | :--- | :--- |
| **Application Load Balancer (ALB)** | **Camada 7** (Aplicação) | HTTP e HTTPS; toma decisões baseadas no conteúdo da solicitação; ideal para aplicações web e microsserviços. |
| **Network Load Balancer (NLB)** | **Camada 4** (Transporte) | TCP, UDP e TLS; altíssima performance, baixíssima latência e suporte a milhões de conexões/explosões repentinas de tráfego. |
| **Gateway Load Balancer (GWLB)** | **Camada 3** (Rede) | Protocolo GENEVE; voltado para inspeção de pacotes e implantação de *appliances* virtuais de firewall e segurança. |

*(Nota: O **Classic Load Balancer — CLB**, que atuava nas camadas 4 e 7, é legado/descontinuado em favor do ALB e NLB).*

---

## 10. Bancos de Dados: Amazon RDS, Amazon Aurora e Amazon DynamoDB

### Amazon RDS (*Relational Database Service*)
* Serviço de banco de dados **relacional** (estruturado em tabelas, linhas e colunas; consultas via SQL) totalmente gerenciado (**PaaS** — a AWS cuida do provisionamento de hardware, instalação, aplicação de *patches* e backups automatizados).
* **Motores (*Engines*) suportados:** MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server, IBM Db2 e **Amazon Aurora**.
* **Arquiteturas de Disponibilidade e Leitura:**
  * **Single-AZ:** Banco em apenas uma Zona de Disponibilidade (menor custo, sem redundância automática de AZ).
  * **Multi-AZ:** Mantém uma cópia *standby* síncrona em outra AZ com **failover automático** em caso de falha na AZ primária (foco em alta disponibilidade).
  * **Réplicas de Leitura (*Read Replicas*):** Cópias assíncronas usadas para absorver consultas de leitura e desafogar o banco principal (foco em desempenho).

### Amazon Aurora
* Banco de dados relacional proprietário criado pela própria AWS, compatível com **MySQL** e **PostgreSQL**.
* **Destaque de prova:** Oferece desempenho até **5 vezes mais rápido que o MySQL** padrão, com alta disponibilidade e durabilidade corporativa.

### Amazon DynamoDB
* Banco de dados **NoSQL (não relacional)** de chave-valor e documento, *serverless* e totalmente gerenciado pela AWS.
* **Características:** Escalabilidade virtualmente ilimitada, criptografia em repouso por padrão e latência consistente na casa de **milissegundos** (muito usado em jogos online, carrinhos de e-commerce e aplicações de altíssima escala).
* **Estrutura de dados:**
  * **Tabela:** Coleção de itens.
  * **Item:** Registro individual (tamanho máximo de **400 KB**).
  * **Atributo:** Campo/propriedade de um item.
  * **Chave Primária:** Pode ser simples (**Chave de Partição**, obrigatória) ou composta (**Chave de Partição + Chave de Classificação / *Sort Key***, opcional, que aumenta a precisão e velocidade nas consultas).

> 📌 **Outros bancos citados na aula:** **Amazon Neptune** (banco de dados de **grafos**) e **Amazon Redshift** (Data Warehouse analítico em escala de **petabytes**).

---

## 11. Infraestrutura como Código (IaC): AWS CloudFormation

* **O que é:** Serviço de **Infraestrutura como Código (*Infrastructure as Code — IaC*)** que permite modelar, provisionar, replicar e gerenciar pilhas (*stacks*) completas de recursos AWS de forma declarativa por meio de arquivos de texto (**templates**).
* **Formatos suportados:** **JSON** ou **YAML**.
* **Principais Benefícios:**
  * Replicar exatamente a mesma arquitetura em diferentes ambientes (Desenvolvimento, Homologação, Produção) ou em múltiplas **Regiões AWS** em poucos minutos.
  * Versionar a infraestrutura e excluir todos os recursos de uma pilha rapidamente com poucos cliques.

---

## 12. Questões de Fixação Resolvidas na Aula

1. **Implantação e Gerenciamento de Aplicações (PaaS):**
   * *Pergunta:* Qual serviço da AWS oferece suporte à implantação e ao gerenciamento de aplicativos na nuvem?
   * *Resposta:* **AWS Elastic Beanstalk** *(o CloudFormation replica infraestrutura; o Beanstalk implanta e gerencia aplicações)*.

2. **Replicação de Infraestrutura entre Regiões:**
   * *Pergunta:* Qual serviço da AWS permite que os usuários criem cópias de recursos em regiões da AWS?
   * *Resposta:* **AWS CloudFormation**.

3. **Migração de Banco Relacional MariaDB com Menor Sobrecarga:**
   * *Cenário:* Uma empresa tem um banco de dados MariaDB local (*on-premises*) e quer movê-lo para a AWS com a menor sobrecarga operacional possível. Qual serviço deve usar?
   * *Resposta:* **Amazon RDS** *(serviço gerenciado que suporta nativamente o motor relacional MariaDB; o DynamoDB é NoSQL)*.

4. **Banco de Dados NoSQL Gerenciado:**
   * *Pergunta:* Qual serviço da AWS fornece capacidade de banco de dados NoSQL na nuvem?
   * *Resposta:* **Amazon DynamoDB**.

5. **Banco Relacional Compatível com MySQL:**
   * *Pergunta:* Qual serviço da AWS é um banco de dados relacional compatível com MySQL?
   * *Resposta:* **Amazon Aurora** *(Neptune é de grafos, Redshift é Data Warehouse de petabytes e DynamoDB é NoSQL)*.

6. **Alcance Global e Latência Mínima para Site:**
   * *Cenário:* Uma empresa hospeda seu site em instâncias EC2 e precisa garantir alcance global e latência mínima aos usuários. Qual serviço deve usar?
   * *Resposta:* **Amazon CloudFront**.

7. **Acesso de Entrada da Internet na VPC:**
   * *Pergunta:* Qual componente deve ser anexado a uma VPC para habilitar o acesso da internet?
   * *Resposta:* **Internet Gateway** *(o "porteiro" da VPC)*.

8. **Firewall Virtual a Nível de Instância EC2:**
   * *Pergunta:* Qual componente da VPC uma empresa pode usar para configurar um firewall virtual em nível de instância do EC2?
   * *Resposta:* **Security Group (Grupo de Segurança)** *(a nível de sub-rede são as **Network ACLs — NACLs**)*.

9. **Benefício do Balanceador de Carga:**
   * *Pergunta:* Qual é o benefício de usar um balanceador de carga com aplicativos em execução na Nuvem AWS?
   * *Resposta:* **Um balanceador de carga pode distribuir/balancear o tráfego entre vários recursos de computação.**

10. **Teste A/B com Percentual de Tráfego (80% / 20%) no Route 53:**
    * *Cenário:* Uma empresa quer direcionar 80% do tráfego para a versão estável do site e 20% para a nova versão. Qual política do Route 53 atende a esse requisito?
    * *Resposta:* **Roteamento Ponderado (*Weighted*)**.

11. **Direcionamento para a Menor Latência no Route 53:**
    * *Cenário:* Uma empresa possui uma aplicação implantada em duas regiões (Norte da Virgínia e Ásia-Pacífico) e deseja direcionar os usuários automaticamente para o endpoint com menor latência. Qual política do Route 53 usar?
    * *Resposta:* **Roteamento Baseado em Latência (*Latency-based*)**.