# Dia 26/09
## Izadora
- Escreveu o detalhamento da análise inicial do projeto, cobrindo resumo, problema de pesquisa, justificativa, objetivos e fundamentação teórica.

# Dia 28/09
## Gabriel
- Terminei as seções do documento de detalhamento do projeto completo que faltavam, e corrigi alguns detalhes que precisavam ser atualizados.

# Dia 30/09
## Gabriel
- Revisei e corrigi mais alguns detalhes do documento do planejamento do projeto.
- Implementei, junto do Claude, o que estava no nosso TODO para até 02/10:
  - o protótipo virou um pacote Python de verdade (`acsplan`), com quatro camadas e interface de linha de comando;
  - **saída legível para o agente de saúde**: roteiro do turno passo a passo, só com o essencial, com os desvios até a unidade em destaque;
  - **os cinco incisos do art. 3º § 4º no domínio** (antes só dois), preservando uma assimetria da lei: no inciso III o encaminhamento é condicional ("quando necessário"), então ele não é imposto como efeito;
  - **algoritmo genético** no roteamento, com reparo de precedência por ordenação topológica;
  - **API de distâncias reais** (OSRM), com cache em disco e queda automática para haversine sem rede;
  - **política de seleção** de quais pacientes entram no turno, por prioridade clínica e atraso, sob orçamento de tempo;
  - **urgência como restrição de precedência** entre pacientes, codificada em STRIPS puro por um contador regressivo;
  - **separação em dois domínios**: um só com o que existe na lei, e outro com três protocolos sintéticos a mais.
- Aqui ainda não havia testado o que foi implementado, por falta de tempo.

# Dia 01/10
## Gabriel
- Realizei os experimentos do projeto com o Claude, para testar se o que havia sido implementado estava funcionando (verdadeiro) e já buscar dados para basear uma conclusão para a nossa hipótese.

# Dia 02/10
## Gabriel
- Fiz com o Claude um esboço para a apresentação de slides referente ao documento de planejamento do projeto (incluindo alguns dados já obtidos), corrigindo os seus erros e defeitos de formatação. 

## Izadora
- A partir do esboço, realizou a produção dos slides da apresentação pro dia 02/10, trabalhando no deck até a versão final.

