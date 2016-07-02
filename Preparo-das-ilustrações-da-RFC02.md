Algumas representações propostas para expressar a arquitetura...

 
## MODELOS GERAIS
...
### Fluxo de dados nos blocos

Diagrama geral das fontes (tipo "dado estruturado" ou tipo "conteúdo textual") ao armazenamento padronizado em banco de dados.

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img02-dataflowFontes.png)  

Diagrama mais detalhado desse fluxo.

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-dataflow-basic01.png)


### Fluxo de dados e camadas

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img04-camadasDetalhe.png)

### Camadas estilo OSI

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img01-camadas-v1.png)  


## MODELOS MAIS DETALHADOS

...

### Camadas e APIs

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img03-camadasBasic.png)    

Legenda: setas representam fluxos no HTTP, exceto entre blocos violeta, onde há a opção de chamada direta de funções (implementadas em *proxy pattern*) no SQL. As setas pontilhadas representam possibilidades de *bypass*.

### Visão MVC das APIs
![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img05-mvc.png)
