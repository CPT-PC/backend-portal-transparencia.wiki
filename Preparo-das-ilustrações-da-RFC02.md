Algumas representações propostas para expressar a arquitetura...

 
## MODELOS GERAIS
...
### Fluxo de dados nos blocos

Diagrama geral, das *fontes* (tipo "dado estruturado" ou tipo "conteúdo textual") ao armazenamento padronizado em *banco de dados*. Fluxo opcional para se intermediar a base de dados com API (*endpoint REST*), que faria a oferta dos dados, via webservices ou microservices, para outras APIs. 

![](https://raw.githubusercontent.com/CPT-PC/backend-portal-transparencia/master/assets/rfc02-img02-dataflowFontes.png)  

Reparar que os dados só precisam eventualmente de algum processamento de consolidação, enquanto os conteúdos, como  no caso do DOM-SP (Diário Oficial do Município de São Paulo), precisam ser convertidos em [texto marcado](https://en.wikipedia.org/wiki/Markup_language) e ainda ter os metadados filtrados durante ou após essa marcação. 

Diagrama mais detalhado desse fluxo, representando também outros aspectos:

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

## DECISÕES E OUTRAS CONVENÇÕES
Sugestão do Jaime, baseada no [blog do open-contracting.org de 2016/06/30, "Getting your data together: routes towards an OCDS API"](http://www.open-contracting.org/2016/06/30/getting-data-together-routes-towards-ocds-api)...
Seriam duas formas distintas de perceber a arquitetura:

* *back-end* se comunicando com *front-end*;

* *back-end* e *front-end* se comunicando através de um *middleware*.

Figuras:

(1) Direct publication from live systems

![](http://www.open-contracting.org/wp-content/uploads/2016/06/directPublication-e1467294942485.png)

(2) Separate OCDS datastore, pull and convert


![](http://www.open-contracting.org/wp-content/uploads/2016/06/pullAndConvert-e1467298731220.png)


(2.5) Separate OCDS datastore, convert and push

![](http://www.open-contracting.org/wp-content/uploads/2016/06/convertAndPush-e1467298769525.png)


(3) Separate OCDS datastore, manual import

![](http://www.open-contracting.org/wp-content/uploads/2016/06/manualImport-e1467298804395.png)


