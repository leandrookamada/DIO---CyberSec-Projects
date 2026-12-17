## ETAPA 1: 
Na etapa 1, precisei baixar as imagens e rodar, foram usadas os seguintes links:
	- [Metasploitable download | SourceForge.net](https://sourceforge.net/projects/metasploitable/)
	- https://cdimage.kali.org/kali-2026.3/kali-linux-2026.3-installer-amd64.iso
Depois disso, subi as duas imagens no VMware e configurei a rede. 
### Config de rede: 
##### Metasploitable:


### Ambiente Kali: 
1. Problema com a rede:
	Na primeira tentativa de subir a máquina, e configurar a placa de rede, eu coloquei tanto conexão NAT, quanto Host-Only. Isso fez com que as duas máquinas estivessem em redes diferentes. Pra resolver isso precisei apenas tirar a conexão NAT.
2. Criação de wordList: 
	Para não ter que ficar escrevendo linha por linha (e pra começar a criar a minha própria wordlist, com tentativas que façam mais sentido pra mim). Criei um repositório ([leandrookamada/wordlists](https://github.com/leandrookamada/wordlists)) para fazer isso. Depois de criar, apenas clonei o repositório para a minha pasta documentos.
3. Problemas com a wordList: 
	Errei, fui mlk. Pensei que rodar usando a WordList seria algo mais rápido, por isso, fez questão de criar lista "com bastante conteúdo", e isso acabou de que deu alguma certa dor de cabeça no sentido de tempo... rs 
	A lista de admin, por exemplo, tinha 80 linhas. cada linha dessa vai rodar todas as senhas, porém, no arquivo de senhas, tinham 12 mil 646 linhas! ai meu patrão, calma lá tbm. 
	Pra resolver isso eu tirei as linhas tudo e deixei apenas algumas poucas.

#### Usando a ferramenta: 
1. **Achando o metasploitable:** sim, eu sei que eu poderia apenas entrar na máquina do metasploitable e dar um `ip a` e descobrir o ip, mas eu queria "simular um ambiente real", e por isso rodei `nmap -sV 192.168.170.1/24` 
		obs: eu poderia ter usado, ao invés da tag -sV, a tag -sn, porém eu não saberia as portas que estão abertas, o que acontece é que a tag -sV (Version Detection) descobre, o que está rodando em cada porta aberta, enquanto a tag -sn (Ping Scan) descobre apenas quais ativos estão ligados ou não. aqui está os exemplos de cada um: 
			**-sV**:![[Pasted image 20261205154250.png]]
			**-sn:**![[Pasted image 20261205154357.png]]
	Beleza, agora que eu achei o ip da outra máquina na rede (192.168.170.128), podemos começar aos testes. 
2. **TESTES DE BRUTE FORCE:** Como a ideia do projeto era usar a ferramenta medusa, primeiro eu tentei entender um pouco das tags, para isso dei um "medusa"
	![[Pasted image 20261205154957.png]]
	Como já temos o ip, a wordlist de admin e de senhas, vamos usar essas tags: 
	- -h: Vamos dizer em qual host/ip vamos fazer os testes 
	- -U: Vamos passar uma lista de de usuários para o teste
	- -P: Vamos passar uma lista de senhas para o teste
	- -M: Vamos escolher o protocolo que vai ser usado. 
	- -t: Vamos dizer quantas tentativas rodam em paralelo. (esse eu vi a professora usando na aula e fui atrás de saber o que era)
	Ok, agora é só rodar, já temos o comando montado. 
		`medusa -h 192.168.170.128 -U admin.txt -P pass.txt -M ftp -t 4`
		OBS: quando eu fui salvar o arquivos, eu salvei todos na pasta "Documentos", e na primeira vez que eu fui acessar tentei: "/Documentos/admin.txt"; Documentos/admin.txt; e até mesmo admin.txt (o que obviamente não daria certo). no final das contas eu desisti, e rodei o código acima dentro da pasta documento, usando o apenas admin.txt e deu certo. 
	![[Pasted image 20261205160333.png]]
3. **ENTRANDO:** Bom, agora que validei que a senha msfadmin e o login msfadmin são validos, basta apenas entrar. 
		 ![[Pasted image 20261205161202.png]]
	