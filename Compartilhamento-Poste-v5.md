
# 🛡️ 1.0 Criação do Projeto 



## 1.2 Escolher Serviço 
```
O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":7
```
## 1.3 Deseja Realizar Orçamento Estimado
**Deve-se validar se o munícipio está coberto pelos serviços da CPFL**


![image](https://user-images.githubusercontent.com/124386955/216668110-b16b0999-905a-4ed7-ab4e-b67822181f7f.png)



```
/api/webservices/validar/empresa?codigoMunicipio=3528403&cnpjCliente=21666653000184
```


 


## 2.0 Criação do Contrato

**Front irá coletar as informações referentes ao projeto** 


## 2.1 Confirmar Dados Para Contrato

**Será mostrado uma tela de confirmação dos dados para o usuários, após a confirmação será realizado um post no endpoint ("/api/criarProjeto/validarprojeto")**

![image](https://user-images.githubusercontent.com/124386955/216677526-e2df629a-3d13-411a-8f43-81e39447c5b8.png)


**ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto")**


![image](https://user-images.githubusercontent.com/124386955/216677810-ca68159e-9cee-49fe-9bde-17ef30c59ca5.png)








## Fluxo de Detalhamento dos EndPoints
##### Request URL (verbo POST) -> ​/api​/criarprojeto)

<details>
  <summary>Endereço do Cliente:</summary>

```json
 "enderecoCliente": {  }
```
## Fluxo de Detalhamento dos EndPoints
```json
{}

```




# 📝 Changelog

### 💡 Feature
#### `1.0.1 - 24/11/2022`
- Update de versão das lib - into orçamento fluxo 13

### 🐛 Bugs
####
- 

### ❓ Questions
####
- 

## 🚀 Funcionalidades previstas
- Endpoint
- 
#### ESPECIFICAÇÃO FUNCIONAL :  https://link.do.arquivo.com
