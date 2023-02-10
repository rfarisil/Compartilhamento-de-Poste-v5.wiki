
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)



## 1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":7*

## 1.3 Deseja Realizar Orçamento Estimado
*Deve-se validar se o munícipio está coberto pelos serviços da CPFL*


![image](https://user-images.githubusercontent.com/124386955/216668110-b16b0999-905a-4ed7-ab4e-b67822181f7f.png)



*/api/webservices/validar/empresa?codigoMunicipio=3528403&cnpjCliente=21666653000184*



 


## 2.0 Criação do Contrato

*Front irá coletar as informações referentes a criação de contrato para a montagem do json. Está etapa de criação de contrato será persistido no mesmo momento em que será criado o projeto (ponto 3.1 da EF), unindo assim as informações.*

## 2.1 Confirmar Dados Para Contrato 

*Será apresentado na tela os dados fornecidos na tela para a verificação do usuário.*

## 2.2 Anexar Arquivos – Contrato 
*Será coletado as informações dos anexos para a criação de contrato, está informação será persistida no mesmo momento em que iremos adicionar os anexos do projeto (ponto 3.2 da EF).**

## 2.3 Criação da negociação dedo Distrato do  Contrato 

*Caso o tipo de negociação de contrato seja do tipo “Distrato” devemos adicionar as seguintes informações no json:*

*(ProjetoCompartilhamentoPoste.InformacoesAdicionaisParaDistrato.RamoAtividadeCliente, ProjetoCompartilhamentoPoste.InformacoesAdicionaisParaDistrato.PontosDesocupados e ProjetoCompartilhamentoPoste.InformacoesAdicionaisParaDistrato.NrAtividadeOuNotaServicoDesocupacao), além de alimentar com o valor 3 o campo ProjetoCompartilhamentoPoste.TipoNegociacaoNo nosso exemplo não se aplica.*


## 2.4 Confirmar Envio do Dados da Negociação Distrato

*Repetirá a etapa 2.1* 

## 2.5 Anexar Arquivos – Negociação Distrato
*Repetirá a etapa 2.2*



## 3.0 Criação do Projeto

*Front irá coletar as informações referentes a criação de projeto para a montagem do json. Está etapa de criação de contrato será unido com o json de criação de contrato*


## 3.1 Confirmar Envio do Projeto 

*Será mostrado uma tela de confirmação dos dados para o usuários, após a confirmação será realizado um post no endpoint ("/api/criarProjeto/validarprojeto")*

![image](https://user-images.githubusercontent.com/124386955/217911852-1463af2d-66b7-4c91-a81d-9fe019fc8d7e.png)

*Ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto")*

![image](https://user-images.githubusercontent.com/124386955/217911953-f5b9d4c3-2e53-477c-8d66-449141736aa9.png)


## 3.2 Anexar Arquivos - Projeto 

*Ao retornar status 200 na etapa anterior será realizado um post no endpoint ("/api/arquivos/salvararquivo"), será adicionado os anexos do ponto 2.2 (criação de contrato) e da parte de criação de projeto*

*Anexos de contrato:*

![image](https://user-images.githubusercontent.com/124386955/217912272-984dc708-894e-48c7-9e0f-6b6ce01df319.png)

![image](https://user-images.githubusercontent.com/124386955/217912309-821c0a09-ebcb-4849-b484-497d64352978.png)

![image](https://user-images.githubusercontent.com/124386955/217912335-1df0c4a7-dbef-496e-8e2c-5daabd9fe5af.png)


![image](https://user-images.githubusercontent.com/124386955/218079357-d3e60763-7ba2-428d-ad64-226ed970d4de.png)

### Anexos de projeto:

![image](https://user-images.githubusercontent.com/124386955/218079581-06448a81-1bc4-4125-b2df-10d9ca2f1d7d.png)

![image](https://user-images.githubusercontent.com/124386955/218079639-366e206b-f363-488e-b3bd-42ae50f9f9fd.png)

![image](https://user-images.githubusercontent.com/124386955/218079708-835e63a4-c26b-4a8c-b6e5-dbc059e40d75.png)

![image](https://user-images.githubusercontent.com/124386955/218079780-fe5da221-2866-4937-9d8d-2aad03e6448a.png)

![image](https://user-images.githubusercontent.com/124386955/218079881-d6526f88-e497-4261-9dac-81e1a83cccfb.png)

![image](https://user-images.githubusercontent.com/124386955/218079944-8cf2f870-ec2c-42a0-a202-0582cffbaf7d.png)

![image](https://user-images.githubusercontent.com/124386955/218080017-5dc16de9-ee4d-48c1-8564-664896d029c9.png)

![image](https://user-images.githubusercontent.com/124386955/218080090-6a9e0ea0-2fd3-4522-b914-0acefba27f20.png)

![image](https://user-images.githubusercontent.com/124386955/218080113-c8c0924e-c5c5-4ce5-905e-b42692799196.png)

![image](https://user-images.githubusercontent.com/124386955/218080135-348ab751-7e43-4fe4-948c-e6d922f1847d.png)

*Após anexar os aquivos iremos chamar o endpoint (/api/finalizarprojeto) para finalizar o projeto*

![image](https://user-images.githubusercontent.com/124386955/218080248-65e98101-5fc9-4a84-9755-b85f4db8a126.png)

*Após finalizar o projeto, foi conferido na tabela inbox_grupo qual foi o “nm_historico_grupo” gerado para que possamos mover para o inbox no endpoint* 











________________________________________________________________________________________________________________
*Front irá coletar as informações referentes a criação de projeto para a montagem do json. Está etapa de criação de contrato será unido com o json de criação de contrato*




### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Classificacao": 7,
    "ds_Titulo": "TESTE FLUXO 7",
    "email_Profissional_Responsavel": "teste@teste.com",
    "enderecoInstalacao": {
        "cd_Segmento": 5,
        "cd_Logradouro": 2020831,
        "cd_Bairro": 145521,
        "cd_Municipio": 3520509,
        "nr_Cep": "13348380",
        "nm_Logradouro": "R ANTONIO CANTELLI",
        "nm_Bairro": "JD MORADA DO SOL",
        "nr_Imovel": "616",
        "cd_Tipo_complemento": "BL",
        "cd_Tipo_complemento_2": "AP",
        "ds_Complemento": "A",
        "ds_Complemento_2": "210",
        "ds_Referencia": "Em frente ao posto de gasolina",
        "ds_Localizacao": "URBANA"
    },
    "enderecoCliente": {
    "cd_Segmento": 5,
    "cd_Logradouro": 2020831,
    "cd_Bairro": 145521,
    "cd_Municipio": 3520509,
    "nr_Cep": "13348380",
    "nm_Logradouro": "R ANTONIO CANTELLI",
    "nm_Bairro": "JD MORADA DO SOL",
    "nr_Imovel": "616",
    "cd_Tipo_complemento": "BL",
    "cd_Tipo_complemento_2": "AP",
    "ds_Complemento": "A",
    "ds_Complemento_2": "210",
    "ds_Referencia": "Em frente ao posto de gasolina",
    "ds_Localizacao": "URBANA"
    },
    "testemunhas": [
    {
        "nome": "LARISSA",
        "sobrenome": "JIMENA PERINI",
        "documento": "46742848642",
        "dtNascimento": "01/01/1990",
        "email": "perine.jimena@gmail.com",
        "telefone": "(19)38476534",
        "celular": "(19)982346543"
    },
    {
        "nome": "MARINA",
        "sobrenome": "FRANCISCO SANTOS",
        "documento": "05842638304",
        "dtNascimento": "01/01/1990",
        "email": "perine.jimena@gmail.com",
        "telefone": "(19)38476534",
        "celular": "(19)982346543",
        "cpf": "31125532505"
    }
    ],
    "projetoInformacoesAdicionais": {
        "Id_Finalidade_Solic": 19
    },
    "cliente": {
        "tipoPessoa": 1,
        "razaoSocial": "ILIARIOS S",
        "nomeFantasia": "Teste",
        "dataInicioAtividadeEconomica": "11/06/2007",
        "cnpj": "08891158000100",
        "telefone": "string",
        "celular": "(19)99140-0808",
        "email": "karina.barrufi@pdg.com.br",
        "codigoNaturezaJuridica": "213-5",
        "IdFinalidadeUso": 280
    },
    "projetoCompartilhamentoPoste": {
        "caracteristicaEmpresa": 1,
        "tipoEmpresa": 1,
        "tipoNegociacao": 1,
        "numeroAtoOutorga": "1234234235",
        "dataAtoOutorga": "2023-02-02T14:39:13.437Z",
        "quantidadePostes": 2,
        "gestorTecnico": {
            "nome": "Lucas Emanuel",
            "cargo": "Analista",
            "email": "lucas.emanuel@teste.com",
            "telefone": "48991959594",
            "enderecoGestorTecnico": {
                "cd_Endereco": 281580,
                "cd_Pessoa": 44896,
                "cd_Segmento": 5,
                "cd_Logradouro": 137952,
                "cd_Bairro": 11843,
                "cd_Distrito": 0,
                "cd_Municipio": 3509502,
                "nr_Cep": "13041350",
                "nm_Logradouro": "R LOGRADOURO PROVISORIO",
                "nm_Bairro": "Provisório",
                "nm_Distrito": "Provisório",
                "nr_Imovel": "539",
                "cd_Tipo_complemento": "casa",
                "ds_Complemento": "casa",
                "ds_Referencia": "escola viva vida",
                "cd_Aer": "CAM001",
                "ds_Localizacao": "teste"
            }
        },
        "gestorComercial": {
            "nome": "André",
            "cargo": "Renan",
            "email": "andre.renan@teste.com",
            "telefone": "48997949596",
            "enderecoGestorComercial": {
                "cd_Endereco": 281580,
                "cd_Pessoa": 44896,
                "cd_Segmento": 5,
                "cd_Logradouro": 137952,
                "cd_Bairro": 11843,
                "cd_Distrito": 0,
                "cd_Municipio": 3509502,
                "nr_Cep": "13041350",
                "nm_Logradouro": "R LOGRADOURO PROVISORIO",
                "nm_Bairro": "Provisório",
                "nm_Distrito": "Provisório",
                "nr_Imovel": "539",
                "cd_Tipo_complemento": "casa",
                "ds_Complemento": "casa",
                "ds_Referencia": "escola viva vida",
                "cd_Aer": "CAM001",
                "ds_Localizacao": "teste"
            }
        },
        "solicitantes": [
            {
                "nomeSolicitante": "Marcos Aurélio",
                "telefoneSolicitante": "51995949697"
            }
        ],
        "CodigoMunicipios": [
            1100015,
            1100023
          ],
          "Rota": [
            {
              "Endereco": {
                "Cd_Logradouro": 111,
                "Cd_Municipio": 333,
                "Cd_Bairro": 222,
                "nm_logradouro": "log 111",
                "nm_municipio": "muni 333",
                "nm_bairro": "bairro 222"
              },
              "NumeroFinal": "ni",
              "NumeroInicial": "nf"
            },
            {
              "Endereco": {
                "Cd_Logradouro": 111,
                "Cd_Municipio": 333,
                "Cd_Bairro": 222,
                "nm_logradouro": "log 111",
                "nm_municipio": "muni 333",
                "nm_bairro": "bairro 222"
              },
              "NumeroFinal": "ni",
              "NumeroInicial": "nf"
            }
          ],
        "informacoesAdicionaisParaDistrato": {
            "ramoAtividadeCliente": "Comercial",
            "pontosDesocupados": 2,
            "nrAtividadeOuNotaServicoDesocupacao": 1
        },
        "plaquetaCliente": "Informativo",
        "grupoEconomico": "Informativo",
        "totalPostes": 20,
        "totalPontosProjeto": 8,
        "pontosNovos": 5,
        "pontosDesocupar": 2,
        "pontosOcupados": 7,
        "pontosRegularizar": 1,
        "totalPontosFaturados": 10
    },
    "representanteLegal": {
        "nome": "Sarah",
        "sobrenoNome": "Rodrigues",
        "cargo": "Proprietária",
        "email": "sarah.rodrigues@teste.com",
        "cpf": "51298432073",
        "rg": "286432961"
    }
}
```

</p>
</details>



🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F07%20%2D%20Compartilhamento%20de%20Postes&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)

______________________________________________________________________________
