🧩 Template Zabbix – Monitoramento do Rancher via Prometheus

Este template foi desenvolvido para integrar o Zabbix ao Rancher, permitindo o monitoramento automatizado de recursos e workloads em clusters Kubernetes, utilizando como fonte de dados o Prometheus configurado no ambiente do Rancher.

🎯 Objetivo

Prover visibilidade completa sobre o estado dos componentes Kubernetes gerenciados pelo Rancher, através de descobertas automáticas (LLD) e coleta de métricas via HTTP Agent, sem necessidade de instalação de agentes adicionais nos nós.

⚙️ Como o Template Funciona

O template utiliza o método HTTP Agent do Zabbix para consultar as APIs expostas pelo Prometheus.
Essas consultas retornam dados JSON que alimentam regras de descoberta (LLD), as quais identificam dinamicamente os seguintes recursos:

🧱 DaemonSets

🚀 Deployments

🗄️ StatefulSets

🧠 Workloads (CPU e Memória)

🌐 Nodes (status de cada nó)

🔁 Pods com reinicializações

Cada regra LLD gera automaticamente item prototypes para capturar métricas como:

Número de réplicas esperadas e disponíveis

Diferença entre réplicas configuradas e em execução

Consumo percentual de CPU e memória

Status de nós e pods

O monitoramento é dinâmico: quando novos componentes são criados no cluster, o Zabbix os detecta automaticamente e começa a monitorá-los.

🧮 Macros e Personalização

O template é flexível e utiliza macros para facilitar a adaptação entre ambientes:

Macro	Função
{$URL}	URL do endpoint Prometheus do Rancher
{$NAMESPACE}	Filtro de namespace (regex)
{$CPU.THRESHOLD}	Limite de alerta para uso de CPU (%)
{$MEM.THRESHOLD}	Limite de alerta para uso de Memória (%)

Essas variáveis podem ser personalizadas por host ou grupo dentro do Zabbix.

🚨 Alertas e Expansões

Embora o template já realize a coleta das principais métricas, ele pode ser facilmente expandido com trigger prototypes, permitindo alertas automáticos, por exemplo:

Quando um Node estiver Offline

Quando Pods apresentarem reinícios consecutivos

Quando réplicas disponíveis forem menores que o esperado

Quando CPU/Memória ultrapassarem os limites configurados

🧠 Principais Benefícios

✅ Descoberta automática de componentes Kubernetes
✅ Sem necessidade de agentes dentro do cluster
✅ Coleta de métricas diretas via Prometheus
✅ Personalização simples através de macros
✅ Pronto para ambientes multi-cluster Rancher

📦 Compatibilidade

Zabbix: 6.4+ (testado em 7.0.x)

Rancher: 2.x

Prometheus: configurado com endpoint HTTP acessível pelo Zabbix Server/Proxy

🌍 Contribuição

Este template é de código aberto e pode ser livremente adaptado ou aprimorado.
Pull requests e sugestões são bem-vindos!
