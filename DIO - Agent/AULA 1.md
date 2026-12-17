### Alguns conceitos: 
### Agente: 
O agente é sistema com autonomia para raciocinar, tomar decisões para cumprir tarefas dentro de um ambiente. Em resumo, "ele é a IA que vc vai falar o que precisa ser feito, ele vai analisar o ambiente, e sozinho ele vai lá e faz, mas dentro do ambiente determinado" 

### Harness: 
O Harness é toda a estrutura por trás do agente, é o que de fato dá capacidade para o modelo, para que ele seja um agente. O harness é o que dá ferramentas, é o que dá o ambiente para que ele trabalhe e as permissões para que ele possa executar as tarefas que foram solicitadas a ele. 

### Modelo: 
O modelo é uma LLM que é usado. Quando você chama um Agente para executar determinada tarefa, ao escolher o modelo, vc está dizendo qual é LLM que vai estar por trás dele. Vamos trabalhar com um exemplo esdrúxulo: Você precisa capinar um lote e vai chamar um agente para isso, você tem 3 opções: 
1. Modelo Militar. Qualidades -> tem uma arma; força bruta; trabalho braçal 
2. Modelo capinador. Qualidades -> tem uma enxada; trabalho braçal; resistência ao sol; 
3. Modelo Bancário -> tem uma gravata e roupa passada; alto poder de raciocínio e contas matemática; sabe dialogar
Para essa tarefa, escolher o Bancário é inútil, ele vai amarrotar a roupa e vai desmaiar em 3 horas de trabalho debaixo do sol. Talvez o militar resolva, mas usar a arma pra tirar grama é inviável. Obviamente tu vai usar o capinador, acho que eu não preciso explicar mais... O exemplo foi esdrúxulo pois na prática a diferença entre os modelos é muito menor, elas variam entre capacidade, velocidade e custo. 
Esses são os modelos, os modelos se diferenciam por vários fatores, desde o que foram treinados para fazer (modelos especialista, como um modelo criado para biotecnologia e outro voltado para cybersec) e a quantidade de parâmetros.  

## Resumo 
harness -> Agente -> Modelo 

O harness é onde você se comunica com o agente e dá a ele a capacidade de executar aquela tarefa
O Agente tem uma instrução para ser executada (não confunda com o conceito de skill) e ele tem autonomia para isso(graças às ferramentas e ambiente provido pelo harness). 
Modelo é uma LLM que está funcionando por trás desse agente. 