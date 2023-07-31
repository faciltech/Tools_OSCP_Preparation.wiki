Durante minha preparação para as certificações, eu sempre procurava uma forma de agilizar meus processos, essa também foi uma forma de otimizar meu tempo durante as enumerações, utilizei o próprio nmap, entretanto o script enumera de inicio as portas abertas, utilizando as seguintes opções:
```
nmap -v -sS --open -p- -Pn <ip>
```
Isso nos trás uma resposta das portas abertas, para nao precisar digitar novamente outro comando, já incluir no scrips a enumeração das portas encontradas.
```
nmap -sC -sV -p <portas> -Pn <ip>
```
Em seguida temos a resposta da numeração.

![image](https://github.com/faciltech/Tools_OSCP_Preparation/assets/3409713/dee0dcb6-832c-44d9-a931-7186cd157aac)
