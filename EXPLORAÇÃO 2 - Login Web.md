Bom, esse aqui eu admito que bati cabeça usando a ferramenta para resolver. A ideia do desafio é usar brute force para tentar invadir uma página de login web, usando medusa. Algumas coisas que eu precisei fazer para resolver isso: 
- Precisei identificar como a página estava funcionando, para isso, acessei ao inspecionar e visualizei como estava a tag. Você vai perceber que se trata de um formulário, e a medusa possui uma tag própria para formulários, que é `web-form`. 
	![[Pasted image 20261205181222.png]]
	- Para usar o `web-form` eu precisei primeiro saber como que isso funciona. O `web-form` funciona da seguinte forma: 
		- `-m FORM:` para dizer o caminho que está a aplicação, exemplo "/login"  \
		- `-m FORM-DATA:` para dizer o que vai ser passado na requisição \
		- `-m DENY-SIGNAL:` para dizer o que vai ser ele deve esperar quando der erro. 