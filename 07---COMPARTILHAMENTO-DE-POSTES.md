
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)



## 1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":7*

## 1.3 Deseja Realizar Orçamento Estimado
*Será verificado a existência de contrato no endpoint (/api/webservices/validar/empresa?codigoMunicipio={codigoMunicipio}&cnpjCliente={cnpjCliente})*

**PRINT**




## 2.0 Criação do Contrato

*Nesta estamos iremos realizar a criação do contrato, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}*

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/759f5322-f551-47df-acf7-5703f064e0c9)

*Posteriormente, iremos buscar o endereço informando o CEP no endpoint (api/internal/getendereco/{cep})*

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/dccbc925-a729-4fb3-aa4d-eb7a9d6a9633)




## 2.1 Confirmar Dados Para Contrato 

*Nesta etapa, o front irá exibir os dados previamente preenchidos pelo cliente ou representante, para confirmação dos dados.*

## 2.2 Anexar Arquivos – Contrato 
*Nesta etapa iremos anexar arquivos contrato*




## 3.1 Confirmar Envio do Projeto 

*Nesse momento será apresentado a tela para envio do Projeto que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*


![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/eac5c9d5-afcb-401f-b095-b5856d014b0c)

*Posteoriormente iremos criar o projeto no endpoint (/api/criarprojeto)*

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/a4d74633-6a88-4184-81b6-4c3bfcccd9f7)


## 3.2 Anexar Arquivos - Projeto 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/f9390c57-ed5c-4ca8-806c-f8953d27a0db)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/ace3f30c-f85e-4954-af8a-fe715ffd570f)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/fb03e554-da56-4187-958b-4c4f69f7cb63)


![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/d457e9e5-96bf-425f-bae4-32078b8c4168)


![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/90dadd8b-8cec-40af-9ef7-cb62a4d43e24)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/be4c1fe8-baa5-4d66-9db4-f4507ab6dc92)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/bca24517-a7cc-4cec-8774-79506b26063c)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/e98ddc65-ec1b-43c2-8be4-662d92df5a02)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/880d4139-d5cf-4f60-b766-5db20c1d2457)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/54a026db-8da3-4d43-a13f-c99115099e1a)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/808568d6-5bbb-4c0a-bddd-5f4f91cf608b)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/43be1fa0-6dfb-4b0e-8150-ff52958f1c79)


![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/9028d622-ffd2-4283-aa4d-40673f7fc423)

![image](https://github.com/rfarisil/Compartilhamento-de-Poste-v5/assets/124386955/3412edef-b394-482e-9231-54a59c46ff72)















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
