# Dia 03/10
## Gabriel
- Pedi ao Claude uma busca na literatura para confirmar se apenas a proposta de usar um algoritmo qualquer no passo 3 do pipeline já era algo inédito. Essa parte não era: embutir regra legal em algoritmo de roteamento já existe há anos (jornada de motoristas na União Europeia), e a arquitetura "rota já pronta, depois verifica a norma" faz parte justamente do Truck Driver Scheduling Problem. 
  - Contudo, nesse sentido, não achamos ninguém que faça isso com a Lei 11.350 e com o passo a passo dentro da visita, e a nossa contribuição é ter medido o custo de manutenção, que a literatura só comenta sem quantificar, além de usar planning como algoritmo, que traz consigo uma facilidade de implementação, já que para outros algoritmos, a cada regra nova adicionada seria necessária uma edição manual (enquanto que pro planejamento isso acontece de forma "automática").
- Implementei com o Claude a realimentação do passo 3 para o passo 2: quando o planning prova que a rota não serve, a camada geométrica gera outra e tenta de novo.
- Geramos também um mapa real da rota e uma demonstração em HTML que mostra o pipeline passo a passo, da microárea inteira até o roteiro final.

# Dia 04/10
## Gabriel
- Corrigi pequenos erros do mapa, troquei o roteirizador padrão do projeto para o algoritmo genético e reexecutamos todos os experimentos para ele: nenhuma conclusão mudou.
- Acrescentamos o E13, que mede a realimentação, e melhoramos a demonstração para explicar por que uma rota é reprovada e a outra, com a mesma distância, é aceita.

# Dia 05/10
## Gabriel
- Montei com o Claude um protótipo para a apresentação final, em HTML, mas não tive tempo de corrigir com calma.

# Dia 07/10
## Gabriel
- Pedi uma cópia da apresentação em .pptx, para podermos editar e como plano B se a máquina da apresentação não abrir o HTML, mais um arquivo separado que é só o slide da demonstração.

# Dia 08/10
## Gabriel
- Revisei o texto dos slides e corrigi todo o conteúdo necessário, deixando uma base dos slides pronta.

## Izadora
- Terminou de estruturar e montar todos os slides da apresentação de forma esteticamente adequada e organizada.

